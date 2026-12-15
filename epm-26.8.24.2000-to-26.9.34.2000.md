# Endpoint Privilege Management release notes

`26.8.24.2000` → `26.9.34.2000`

## Summary

A System Settings rule and an application elevation rule can both arrive under `EPMElevationRulesAdapter`. How does EPM know which policy to compare with the local copy?

In `26.9.34.2000`, the consistency check looks inside the Windows Declared Configuration document. The same build adds more detail to elevation outcomes and changes how Network Settings compares IP addresses.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| `26.8.24.2000` | Unavailable | 11,718,656 | `{0C677F25-B29D-40BC-9F97-2F26D6E41EB1}` |
| [26.9.34.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.9.34.2000/EPMAgent.msi) | 2026-10-09 | 11,599,872 | `{F3729E54-AFFF-4C93-BBA5-0A22EEFBDE8C}` |

The UpgradeCode is `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`. The baseline `EPMAgent.msi` came from a separate saved copy. Its version comes from the MSI Property table. No blob date or original download URL was available for that copy.

| Change since 26.8.24.2000 | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 110 | 0 | 0 |
| EPM methods | 27 | 25 | 12 |
| All managed methods including EPM | 211 | 96 | 72 |

Both packages contain 177 files. 67 files match byte for byte. All five installer sequence tables match. Only the version text changes in five of the 52 custom actions.

### Main code/data change

#### Identifying a System Settings rule

The earlier consistency check passed the document’s class name to `PolicyTypeFromClassName`. The new check passes the document to `WinDCUtils::PolicyTypeFromDocument`.

For an `EPMElevationRulesAdapter` document, the helper checks `ExtendedProperties` for `PolicyType` set to `systemSettingRules`. It returns the System Settings policy type when that test succeeds. Otherwise the existing class name mapping applies.

#### Recording how an elevation request ended

`PrivilegeWorker::ProcessMessage` now calls `ProcessMessageCore`. The outer method records the result and success flag from `RequestContext`. It can classify an exception and emit an operation event with the handler type and IPC context. The self elevation path records outcomes including `UserDeclined`, `MissingJustification` and `ConsentUiFailed`.

#### Comparing IP addresses

`AddressExistsOnInterface` and `SetPreferredSourceAddress` now use `AreSameIpAddress`. It strips a zone suffix, tries to parse both addresses and compares the parsed values. If either parse fails, it compares the remaining strings without regard to case.

## Why it matters

### Facts

The older build already contained `IsSystemSettingRulesDocument`. Its 186 byte body is unchanged. The new part is where the consistency check uses that information.

The earlier network code used `String.Equals` directly. The new helper can compare the IPv6 values `fe80::1%12` and `fe80:0:0:0:0:0:0:1` as equal after removing the zone and parsing the two representations. The address lookup still operates within the selected interface and address family.

### Interpretation

If EPM reports a policy mismatch, the document class alone can leave an important detail out. Check which policy type the agent derived from the document, then compare the policy identity and version.

For an elevation failure, a user declining the prompt and the prompt failing to open now have distinct result labels. That gives you a more specific place to start when those events are available.

## Changed components

### MSI/package

The service file version moves from `6.2608.24.2000` to `6.2609.34.2000`. The AMD64 and ARM64 driver files match the baseline.

### Shared libraries

The shared client libraries move from `7.1.1.54` to `7.1.2.8`. The package now includes `FlightConfigurationFactory::Create` and `FlightEnvironmentFilterResolver::TryGetFilterValue` in the shared flighting library. The EPM allowed lists add the names `DynPinAuditEnabled` and `DynPinEnabled`. Their presence does not establish a device’s effective configuration.

All 71 nonempty managed resource sections match the previous build. This includes the language resources for both user interfaces.

### Payload refresh

| File | 26.8.24.2000 bytes | 26.9.34.2000 bytes |
| --- | --- | --- |
| `EpmService.exe` | 378,192 | 380,280 |
| `EpmCommon.dll` | 414,072 | 416,080 |
| `EpmElevate.exe` | 251,728 | 252,240 |
| `Microsoft.Management.Clients.Flighting.dll` | 53,072 | 56,120 |
| `EpmAdapter.dll · AMD64` | 570,704 | 570,704 |
| `EpmClientStub.exe` | 609,616 | 445,264 |

## Mermaid function flow

### How the consistency check identifies the policy

```mermaid
flowchart TD
    A["PerformConsistencyCheck reads active documents"] --> B["PolicyTypeFromDocument"]
    B --> C{"Elevation rules adapter?"}
    C -->|Yes| D["Read PolicyType from ExtendedProperties"]
    D --> E{"System Settings rule?"}
    E -->|Yes| F["Select the System Settings policy type"]
    C -->|No| G["Use the class name mapping"]
    E -->|No| G
    F --> H["Compare the policy identity and version"]
    G --> H

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    class A start
    class C,E check
    class B,D,F,G action
    class H result
```

### How EPM records the outcome of an elevation request

```mermaid
flowchart TD
    A["ProcessMessage receives the request"] --> B["ProcessMessageCore handles the request"]
    B --> C{"Exception during processing?"}
    C -->|Yes| D["ClassifyProcessMessageException"]
    C -->|No| E["Use the result from the selected handler"]
    D --> F["Read the outcome from RequestContext"]
    E --> F
    F --> G["Log success, result and handler type"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    class A start
    class C check
    class B,D,E,F action
    class G result
```

### How Network Settings compares two IP addresses

```mermaid
flowchart TD
    A["Compare addresses on the selected interface"] --> B["StripZoneId removes any zone suffix"]
    B --> C{"Can both addresses be parsed?"}
    C -->|Yes| D["Compare the parsed IP addresses"]
    C -->|No| E["Compare the text without regard to case"]
    D --> F{"Do the values match?"}
    E --> F
    F -->|Yes| G["Return true"]
    F -->|No| H["Return false"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class C,F check
    class B,D,E action
    class G result
    class H skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `PolicyConsistencyEnsurer::PerformConsistencyCheck` | 1,824 | 1,846 |
| `WinDCUtils::PolicyTypeFromDocument` | Absent | 52 |
| `WinDCUtils::IsSystemSettingRulesDocument` | 186 | 186 |
| `PrivilegeWorker::ProcessMessage` | 1,124 | 285 |
| `PrivilegeWorker::ProcessMessageCore` | Absent | 1,185 |
| `NetworkSettingsHelper::AreSameIpAddress` | Absent | 51 |
| `NetworkSettingsHelper::StripZoneId` | Absent | 34 |

The predicate inside `PerformConsistencyCheck` changes its call from `PolicyTypeFromClassName` to `PolicyTypeFromDocument`. The earlier helper to interpret System Settings documents is present in both packages. The new request outcome fields are `ProcessMessageResult` and `ProcessMessageSuccess`. The code also adds a diagnostic for a consistency check with no active documents.

Matching rows by primary key across 27 MSI tables gives 129 changes. Each of the three upgrade ranges has a new key, so the count includes three removed keys and three added keys.

`CustomAction` 5 · `File` 109 · `MsiFileHash` 5 · `Property` 2 · `Registry` 2 · `Upgrade` 6.

Managed method bodies across 106 assemblies per build total 101,322 → 101,346. The EPM subset accounts for 7,013 → 7,026. Methods match by MSI file key, type, name and signature. A signature change counts as a removal and an addition. The counts include generated methods and each packaged copy of a library.

<details>
<summary>MSI hashes calculated from the packages</summary>

`26.8.24.2000`  
`AF768D358B7F03DED1CCC023DFD9D775CAAC427BEE78237FF7C16785692F49D7`

`26.9.34.2000`  
`0DDDDB9D810C5604EC0E2B4F0DBC089205B2DAFB27448ACE05C96E58EB5CAD98`

</details>

## Uncertainty

The IP addresses are an illustration of the comparison. The MSI cannot establish how often a policy mismatch occurred, whether a given network issue was resolved or which outcome fields are visible in Intune reporting.
