# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

HelloCard ("State Transaction Manager") is a legacy Win32 C++ telephony application for Dialogic boards. It runs a prepaid-calling-card IVR. Incoming SS7 calls are answered and authenticated against a SQL Server database, then bridged to an outgoing SS7 trunk while the call is billed. The original code dates from 2002–2008 (Tritel Technologies).

## Build

- Windows only. Open `HelloCard.sln` in Visual Studio 2017 (toolset `v141`, Win32, MultiByte charset, no MFC; uses ATL for `CRegKey` and OLE DB). It cannot be built on macOS or Linux, so you can only edit and reason about the code there.
- Configurations are `Debug|Win32` and `Release|Win32`. From a VS Developer prompt, run: `msbuild HelloCard.sln /p:Configuration=Release /p:Platform=Win32`
- External dependencies that are **not** in the repo:
  - The Dialogic SDK headers and libs: `srllib.h`, `dxxxlib.h`, `dtilib.h`, `gclib.h`, `libgcs7.h`, `gcisdn.h`, `sctools.h`, and the libs `libgc`, `libdxxmt`, `libsrlmt`, `libdtimt`, `libfaxmt`, `sctools`.
  - log4cplus 1.0.2, expected at `$(SolutionDir)log4cplus-1.0.2\` (`include\` and `msvc6\Release\log4cplus.lib`). `log4cplus.dll` is committed at the root.
- The `tools/tester/` project is a small console app that links only `src/data/DatabaseSupport2.cpp`, so you can try the database layer without Dialogic hardware. There is no automated test suite.

### Layout and includes

- The compiled sources live under `src/<layer>/`: `app`, `core`, `telephony`, `callflow`, `tritel` and `data`. `HelloCard.vcxproj` (at the root) adds every `src/*` directory to the include path, so includes use bare file names (`#include "line.h"`) and not relative paths. When you add a file, put it in the folder for its layer and add it to both `HelloCard.vcxproj` and `HelloCard.vcxproj.filters`.
- Includes are lower-case while the file names on disk are mixed-case. This works because Windows is case-insensitive; keep that in mind when grepping on macOS or Linux.
- `legacy/` holds earlier-generation code that is **not** compiled. It references headers that no longer exist. `src/data/DatabaseSupport.h` is still used for its record structs (`CALLRATE`, `CUSTOMERTYPE`, etc.).
- `CLineManager` is implemented in **`src/telephony/PhoneLine.cpp`** (declared in `PhoneLine.h`).

## Architecture

**Entry point and UI** (`HelloCard.cpp`): a plain Win32 `WinMain` with a ListView that shows per-channel status, plus dialogs that write configuration to the registry. It sets up log4cplus (rolling `hello_card.log`, logger name `"default"`) and calls `init_timers()`. It owns the global `CLineManager g_LineManager`, calls `Initialize()` (`gc_Start`) at startup and `Start()` from the UI.

**Line layer** (Global Call / SRL wrappers):
- `CLineManager` (`PhoneLine.cpp`) enumerates Dialogic voice boards and creates a `CSS7Line` for each channel index in the SS7 range read from the registry. It runs one event thread (`ThreadProc` → `sr_waitevt` → `Process_Event` → `gc_GetMetaEvent`). GC events are routed through `metaevent.usrattr` (the `CLine*`). Non-GC events are routed through `m_mapLine[evtdev]`. Custom control events are posted with `sr_putevt` as `SRL_USER_EVENT` (555) and 556.
- `CLine` (`Line.cpp`) is the abstract channel. It wraps `gc_*`/`dx_*` calls (answer, drop, play, get digits, make call) and turns raw events into `On*` virtual callbacks. `CSS7Line` is the concrete subclass in use.
- `CLine` derives from `CObservableMixin`. Each event is forwarded to the registered `ILineObserver`s, which are the only way higher layers learn about line events.

**Call-flow layer** (observers attached to lines):
- `CCallProcessor` (`CallProcessor.cpp`) is the base state machine. It provides `SetState`/`OnStateChange`, async `PlayFile`/`GetDigits` with `OnPlayFileTerminate`/`OnGetDigitsTerminate` completions, and control transfer between processors (`Transfer` / `ReturnControl` / `Suspend` / `Resume`). States start at `CFS_USER` (0x2000).
- `CLineHandler` binds a handler to exactly one `CLine`.
- `CAnswerMachine` (inbound IVR) = `CLineHandler` + `CCallProcessor`. The concrete class is `Tritel::CTritelIVR` (`tritelivr.cpp`). Its call-flow states are the `#define`s at the top of `tritelivr.h`, covering language selection, PIN/authentication, balance playback, recharge and destination entry.
- `CCallConnector` (`LineConnector.cpp`) is a mediator for outbound legs. It dials out and bridges the incoming line to the outgoing one. The concrete class is `Tritel::CTritelCallConnector`, which tracks call duration and updates charges and the call log in the DB.
- Line pool split: channels with index ≥ the SS7 `OSTART` get a connector (outbound pool). All others get an IVR (inbound pool). The split is done in `CLineManager::AddToIVRPool`/`AddToConnectorPool`. `Tritel::CTritelLineManager` duplicates this logic but is not the instance that is actually used.
- Typical call: an inbound `CTritelIVR` collects the PIN and destination, then calls `MakeOutCall`. That queries `GetCallRate`, picks a free connector with `PickOutLineConnector`, and calls `CTritelCallConnector::Transfer(*this, rate)`. Control is handed back to the IVR with `ReturnControl` when the outbound leg ends.

**Configuration** comes entirely from the Windows registry under `HKLM\Software\Tritel\Hello\`:
- `Phrases` holds the vox prompt directory and `IpAddress` the server IP. Both are read by the `CConfiguration` singleton. Prompts are resolved with `GetVoxFile` / `GetLangVoxFile` (English/Sinhala/Tamil subfolders). Prompt IDs are in `VoiceHeader.h`.
- `Board\SS7` holds `ISTART`, `IEND`, `OSTART` and `OEND` (the channel index ranges).
- `DataSource` holds `DataSource`, `CataLog`, `UserId` and `PassWord`.

**Database**: `Tritel::CDatabaseSupport2` is a singleton built on ATL OLE DB (`SQLOLEDB`). It calls stored procedures with `CCommand<CManualAccessor>` and hand-numbered parameter entries. When you change a stored procedure signature, the parameter indices, sizes and `CreateParameterAccessor` count must match the struct in `DatabaseSupport.h` exactly.

## Conventions

- Logging uses log4cplus macros (`LOG4CPLUS_INFO(DEFAULT_LOGGER, ...)`). `DEFAULT_LOGGER`, `LINE_LOGGER`, `IVR_LOGGER` and `CONNECTOR_LOGGER` all point to the `"default"` logger.
- All Dialogic calls are asynchronous (`EV_ASYNC`). Handle completion in the matching `On*Complete` callback, not inline.
- `docs/metrics/` is a generated LocMetrics report, and `third_party/log4cplus/log4cplus.dll` is the runtime DLL. Neither is source.
