# Endpoint Privilege Management release notes

`26.9.34.2000` → `26.10.26.2000`

## Summary

What happens if the support approval service returns HTTP 302?

In `26.9.34.2000`, the response check let a status below 400 continue to success processing. In `26.10.26.2000`, the new helper accepts only 200 through 299. That changes what happens when the agent actually receives a redirect response.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.9.34.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.9.34.2000/EPMAgent.msi) | 2026-10-09 | 11,599,872 | `{F3729E54-AFFF-4C93-BBA5-0A22EEFBDE8C}` |
| [26.10.26.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.10.26.2000/EPMAgent.msi) | 2026-10-21 | 11,673,600 | `{F1B5BA65-B893-4173-9A12-09040D4EAC1F}` |

The UpgradeCode is `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`.

| Change since 26.9.34.2000 | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 83 | 3 | 0 |
| EPM methods | 30 | 40 | 35 |
| All managed methods including EPM | 463 | 1,575 | 585 |

The file count rises from 177 to 180. 94 files match byte for byte. All five installer sequence tables match. Only the version text changes in five of the 52 custom actions.

### Main code/data change

#### Support approval requests

`SupportApproveConnection::IsSuccessfulHttpStatusCode` checks for a value greater than or equal to 200 and less than 300. Both endpoint discovery and the elevation request use that test.

For the request itself, `ProcessHttpResponse` separates success from a pending request conflict and other failures.

| Response reaching the handler | Previous build | Current build |
| --- | --- | --- |
| 200 through 299 | Continue to success processing | Continue to success processing |
| 300 through 399 | Continue to success processing | Record an HTTP failure and throw an HTTP exception |
| 409 | Record a pending request conflict | Keep the pending request conflict event |
| Other codes of 400 or above | Record an HTTP failure | Record an HTTP failure |

An HTTP success only takes the response to the next processing step. The support decision is separate.

#### Exception messages

`TelemetryHelper::SanitizeExceptionMessage` replaces recognized file paths with `<filepath>`. Call sites include rule lookup, rule match processing, consent error handling and request handling. The helper contains patterns for local paths and network shares.

#### Network Settings and window cleanup

The adapter discovery methods each gain two disposal calls and two extra `finally` regions. `EpmElevateWindowBase` now tracks the user preference subscription and contains cleanup for it when the window closes.

## Why it matters

### Facts

The 409 conflict event was already present. The new code moves that branch into `ProcessHttpResponse`. The new test changes which status codes can reach `ProcessSuccessResponse`.

Only two of the 71 managed resource sections changed. The Spanish resources update three window titles for combined settings, Network Settings and Time Sync. The Portuguese resources for Portugal update the Time Sync title.

### Interpretation

A redirect visible in a network capture can be handled before the response reaches EPM. For a support approval failure, check which status reached the agent. If it was 302, the new handler takes the failure path. If it was 409, look for a pending request.

The new file path placeholder also explains why some exception messages may contain less detail about the local file.

## Changed components

### MSI/package

Three new file entries are copies of `NOTICE-dynpin-cxx.txt`. No payload file was removed. All 42 native `.text` sections match the previous build.

### Service and dependencies

`FlightingFactory::GetFlightConfiguration` now reads the registration environment and uses the shared `FlightConfigurationFactory::Create` method. That factory first appeared in the preceding package in this series.

`Microsoft.Identity.Client.dll` moves from `4.85.2.0` to `4.88.0.0`. TraceEvent moves from `3.2.1.0` to `3.2.6.0`. The two SelfServicePortal libraries move from `6.0.4084.0` to `6.1.365.174`. The portable library alone accounts for 1,263 of the 1,575 added managed method bodies.

### Payload refresh

| File | 26.9.34.2000 bytes | 26.10.26.2000 bytes |
| --- | --- | --- |
| `EpmConsentUI.exe` | 293,712 | 293,752 |
| `EpmCommon.dll` | 416,080 | 416,592 |
| `EpmElevate.exe` | 252,240 | 252,280 |
| `EpmService.exe` | 380,280 | 380,792 |
| `Microsoft.Identity.Client.dll` | 1,280,824 | 1,291,544 |
| `Microsoft.Diagnostics.Tracing.TraceEvent.dll` | 3,299,864 | 3,323,192 |

## Mermaid function flow

### How the elevation request handles an HTTP response

```mermaid
flowchart TD
    A["IWSPostElevationRequest receives the response"] --> B["ProcessHttpResponse reads the status"]
    B --> C{"HTTP 200 through 299?"}
    C -->|Yes| D["ProcessSuccessResponse reads the response"]
    C -->|No| E{"HTTP 409?"}
    E -->|Yes| F["Record the conflict with a pending request"]
    E -->|No| G["Record the HTTP failure"]
    F --> H["Throw an HTTP exception"]
    G --> H

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class C,E check
    class B,G action
    class D result
    class F,H skip
```

### What happens to file paths in selected exception messages

```mermaid
flowchart TD
    A["A service operation catches an exception"] --> B["Call SanitizeExceptionMessage"]
    B --> C{"Recognized file path in the message?"}
    C -->|Yes| D["Replace matching paths with a placeholder"]
    C -->|No| E["Keep the original message"]
    D --> F["Use the resulting text at the logging call site"]
    E --> F

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class C check
    class B,D action
    class F result
    class E skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `SupportApproveConnection::IsSuccessfulHttpStatusCode` | Absent | 19 |
| `SupportApproveConnection::ProcessHttpResponse` | Absent | 94 |
| `SupportApproveConnection+<IWSPostElevationRequest>d__12::MoveNext` | 1,153 | 1,043 |
| `TelemetryHelper::SanitizeExceptionMessage` | Absent | 138 |
| `NetworkAdapterHandler::GetAdaptersFromWMI` | 901 | 938 |
| `NetworkAdapterHandler::CreateAdapterInfoFromWMI` | 1,117 | 1,160 |
| `FlightingFactory::GetFlightConfiguration` | 61 | 107 |

The earlier request and endpoint methods both compare the status with 400. The new helper uses 200 and 300 as its bounds. The endpoint method stays at 889 IL bytes even though its call changes. For the translated titles, the comparison reads the actual resource values inside `EpmElevate.resources.dll`.

Matching rows by primary key across 27 MSI tables gives 193 changes. Each of the three upgrade ranges has a new key, so the count includes three removed keys and three added keys.

`CustomAction` 5 · `File` 172 · `Media` 1 · `MsiFileHash` 5 · `Property` 2 · `Registry` 2 · `Upgrade` 6.

Managed method bodies across 106 assemblies per build total 101,346 → 102,336. The EPM subset accounts for 7,026 → 7,031. Methods match by MSI file key, type, name and signature. A signature change counts as a removal and an addition. The counts include generated methods and each packaged copy of a library.

<details>
<summary>MSI hashes calculated from the packages</summary>

`26.9.34.2000`  
`0DDDDB9D810C5604EC0E2B4F0DBC089205B2DAFB27448ACE05C96E58EB5CAD98`

`26.10.26.2000`  
`6914ECF5B47F009A28CBE3DC0B1FA27E30087C2DA52CFC982BBF90C4C4520AAA`

</details>

## Uncertainty

HTTP 302 is an example of a response that takes a different branch. No live redirect, support approval or failed request was observed. The sanitization check covers the identified calls. Other logs can still contain file paths.
