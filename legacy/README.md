# Legacy modules

These files come from earlier generations of HelloCard (v2/v3, 2002–2007). They are **not part of the build**: they are not referenced by `HelloCard.vcxproj`, and some of the headers they include (`callflow.h`, `cellcallflow.h`, `linemanager.h`) no longer exist. They are kept to show how the system evolved:

| File(s) | What it was |
|---|---|
| `DomesticCallFlow`, `CellCallFlow`, `TN110CallFlow` | Pre-v4 procedural call flows for domestic PIN cards, mobile (cell) calls and TN110 payphones |
| `IsdnLine` | ISDN PRI line implementation, which v4 replaced with SS7-only deployment |
| `DatabaseSupport.cpp`, `DatabaseAdaptor`, `TritelDatabase` | The original raw OLE DB data layer, which v4 replaced with `src/data/DatabaseSupport2` |
| `Registry`, `List`, `LineManager.cpp`, `ProcessEvent.cpp`, `TerminationParam.cpp` | Helpers and event loop from the v2/v3 design |
| `hellospCustomerType.h` | Wizard-generated ATL attributed consumer (connection string redacted) |
