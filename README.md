# HelloCard: Prepaid Calling Card IVR & Call Switching System

> **Historical project (2002–2009).** HelloCard is a real-time telephony application built in C++ for **Tritel Technologies**, a Sri Lankan payphone and prepaid-card operator. It ran in production on Dialogic telephony boards connected to the national SS7 network. It is published here as a portfolio piece. The code uses the C++ and Win32 conventions of its era and depends on proprietary hardware SDKs, so it is meant to be read rather than built.

---

## What it did

HelloCard (shown on screen as *State Transaction Manager v4.4.3*) answered calls to Tritel's prepaid calling-card number and handled each call end to end:

1. **Answered** inbound calls on SS7 E1 trunks.
2. **Ran an IVR** in **Sinhala, Tamil and English**: language selection, PIN entry, card authentication, balance playback ("you have *N* rupees…"), recharge, and destination-number entry.
3. **Rated the call in real time** against a SQL Server back end (stored procedures `spCallRate`, `spCustomerType` and others). It worked out the tariff blocks and the talk time the remaining balance allowed.
4. **Switched the call** by seizing a free outbound SS7 channel, dialing the destination (local, mobile or IDD), and bridging both legs across the SCbus.
5. **Billed while the call was live**. A per-call timer cut the call off when the balance ran out. On hang-up the system wrote call charges and a CDR back to the database.

Each E1 carries 30 channels, and the system handled up to **12 × E1 (360 simultaneous channels)**. Every channel ran its own asynchronous state machine, and a single Global Call event pump drove all of them.

## Architecture

```mermaid
flowchart TB
    subgraph App["App: Win32 GUI (src/app)"]
        UI["Main window + ListView<br/>per-channel live status"]
        CFG["Config dialogs<br/>(writes HKLM registry)"]
    end

    subgraph Tel["Telephony layer (src/telephony)"]
        LM["CLineManager<br/>board discovery · event pump thread"]
        L["CLine (abstract)<br/>gc_* / dx_* wrapper"]
        SS7["CSS7Line"]
        OBS(["ILineObserver<br/>(Observer)"])
    end

    subgraph Flow["Call-flow layer (src/callflow)"]
        CP["CCallProcessor<br/>async state machine · control transfer"]
        AM["CAnswerMachine<br/>inbound leg"]
        CC["CCallConnector<br/>outbound leg (Mediator)"]
    end

    subgraph Biz["Tritel business logic (src/tritel)"]
        IVR["CTritelIVR<br/>PIN · balance · recharge · dialing"]
        TCC["CTritelCallConnector<br/>metering · charging · CDR"]
    end

    DB[("SQL Server<br/>stored procedures")]
    HW{{"Dialogic boards<br/>SS7 E1 trunks"}}

    HW <--> LM
    LM -- "dispatches METAEVENTs" --> L
    SS7 -. extends .-> L
    L -- notifies --> OBS
    OBS -. implemented by .-> CP
    CP --> AM & CC
    AM --> IVR
    CC --> TCC
    IVR -- "transfer control" --> TCC
    IVR & TCC -- "CDatabaseSupport2 (OLE DB)" --> DB
    LM -.-> UI
```

### Design highlights

- **Event-driven core.** One worker thread blocks on `sr_waitevt` / `gc_GetMetaEvent`. Global Call events reach their `CLine` through the event's user attribute, and raw voice events are looked up by device handle. All media and signalling operations (`gc_AnswerCall`, `dx_play`, `dx_getdig`, `gc_MakeCall`) are asynchronous, and each completion arrives as a virtual `On*Complete` callback.
- **Observer pattern** (`ILineObserver` / `CObservableMixin`). Lines know nothing about business logic. They publish events, and call-flow objects subscribe to them.
- **Call processors as state machines** (`CCallProcessor`). Each processor offers async `PlayFile` / `GetDigits`, language-aware prompt lookup, and **transfer of control**: the inbound IVR suspends and hands the caller to an outbound connector, and control comes back with `ReturnControl` when the far end hangs up.
- **Mediator for bridging** (`CCallConnector`). It owns the outbound leg, routes the SCbus timeslots between the two lines, maps network failures (busy, no answer, unassigned number, congestion) to IVR outcomes, and enforces the time the balance allows.
- **Channel pools.** The registry defines inbound and outbound SS7 channel ranges. At start-up every channel gets either an IVR (inbound pool) or a connector (outbound pool).
- **Configuration in the registry** under `HKLM\Software\Tritel\Hello\`, which holds the voice prompt path, server IP, SS7 channel ranges and database connection.

### A call through the system

```mermaid
sequenceDiagram
    participant Caller
    participant In as CSS7Line (in)
    participant IVR as CTritelIVR
    participant DB as SQL Server
    participant Con as CTritelCallConnector
    participant Out as CSS7Line (out)
    participant Dest as Destination

    Caller->>In: SS7 IAM (call offered)
    In->>IVR: OnCallOffered → answer
    IVR->>Caller: Welcome · language · PIN prompts
    Caller->>IVR: DTMF digits
    IVR->>DB: spCustomerType (authenticate, balance)
    IVR->>Caller: Balance / enter destination
    IVR->>DB: spCallRate (tariff, available time)
    IVR->>Con: Transfer(rate)
    Con->>Out: gc_MakeCall
    Out->>Dest: SS7 IAM
    Dest-->>Out: Answer
    Con->>Con: route timeslots + start balance timer
    Note over Caller,Dest: Conversation
    Dest-->>Out: Release (or balance timer expires)
    Con->>DB: update charges + CDR
    Con->>IVR: ReturnControl
    IVR->>Caller: Thank you · drop
```

## Repository layout

```
HelloCard.sln / HelloCard.vcxproj   Visual Studio solution & main project
src/
  app/          WinMain, Win32 GUI (ListView status, config dialogs), timers, resources
  core/         Registry-backed configuration singleton, critical-section helper
  telephony/    CLineManager event pump, CLine/CSS7Line, observer interfaces, tones
  callflow/     CCallProcessor state machine, CAnswerMachine, CCallConnector
  tritel/       Tritel-specific IVR flow, metered connector, voice prompt IDs
  data/         ATL OLE DB stored-procedure access (CDatabaseSupport2) + record structs
tools/tester/   Console harness for exercising the DB layer without Dialogic hardware
legacy/         Earlier-generation modules (v2/v3 call flows, ISDN line, ODBC layer) kept
                for reference; not part of the build
docs/metrics/   LocMetrics source-code metrics report
third_party/    Runtime DLL for log4cplus
```

## Tech stack

| Area | Technology |
|---|---|
| Language | C++ (pre-C++11), Win32 API, ATL |
| Telephony | Dialogic **Global Call API**, SRL, Voice (`dx_*`), DTI, SCbus routing (`sctools`), SS7 (`libgcs7`) |
| Database | Microsoft SQL Server via ATL OLE DB consumer templates (`SQLOLEDB`), stored procedures |
| Logging | log4cplus 1.0.2 (rolling file appender) |
| Platform | Windows 2000 / XP, Visual Studio (originally VS .NET 2003, project upgraded to VS2017 / v141) |

## Building (for reference)

This project **cannot be built without the proprietary Dialogic System Release SDK** and the matching boards. If you have them:

1. Install the Dialogic SDK so that its headers and libraries (`gclib.h`, `dxxxlib.h`, `libgc.lib`, `libdxxmt.lib`, …) are on the VC++ include and library paths.
2. Place log4cplus 1.0.2 at `log4cplus-1.0.2\` next to the solution.
3. Open `HelloCard.sln` in Visual Studio 2017+ and build `Release|Win32`.
4. Configure `HKLM\Software\Tritel\Hello\` with:
   - `Phrases`: the folder that holds the `.vox` prompts
   - `IpAddress`: the server IP
   - `Board\SS7`: `ISTART`, `IEND`, `OSTART` and `OEND`
   - `DataSource`: the SQL Server connection

## History & credits

- **v2 (2002–2003)**: original procedural implementation by A. T. Lloyd at Tritel Technologies (Pvt) Ltd.
- **v4 (2008–2009)**: object-oriented re-architecture by **Mihindu Paul**: the line/observer abstraction, the call-processor state machines with control transfer, the call connector mediator, the Tritel IVR rewrite, log4cplus logging and the OLE DB data layer.

All trademarks belong to their respective owners. This code is shared for educational and portfolio purposes.
