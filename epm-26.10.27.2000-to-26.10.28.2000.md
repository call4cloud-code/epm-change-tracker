# Endpoint Privilege Management release notes

`26.10.27.2000` → `26.10.28.2000`

## Summary

Out of 102,336 managed method bodies, one changed in `26.10.28.2000`.

`FlightEnvironmentFilterResolver::TryGetFilterValue` now returns an environment filter for `UsSec` and `UsNat`. Those environment names already existed in the previous build. What was missing in this method was the value to return for each one.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.10.27.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.10.27.2000/EPMAgent.msi) | 2026-10-28 | 11,665,408 | `{C0BA7A6E-B08A-492C-9DB4-4A0D9BA43232}` |
| [26.10.28.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.10.28.2000/EPMAgent.msi) | 2026-10-30 | 11,714,560 | `{DDB6DDDD-0B06-4549-90AD-790FCC003145}` |

The UpgradeCode is `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`.

| Change since 26.10.27.2000 | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 113 | 0 | 0 |
| EPM methods | 0 | 0 | 0 |
| All managed methods including EPM | 1 | 0 | 0 |

Both packages contain 180 files. 67 files match byte for byte. All five installer sequence tables match. Only the version text changes in five of the 52 custom actions.

### Main code/data change

`EpmService.exe` calls the shared configuration factory with the registration environment. When the factory needs to derive an environment filter, it calls `TryGetFilterValue`. A successful lookup adds the returned value to the `environment` filter.

| Registration environment | `26.10.27.2000` | `26.10.28.2000` |
| --- | --- | --- |
| `UsSec` | No mapping | `RXP` |
| `UsNat` | No mapping | `EXP` |
| `Production` | `PE` | `PE` |
| `Fairfax` | `FXP` | `FXP` |

The resolver grows from 162 to 192 IL bytes. Both new branches return success. When no mapping exists, the factory has a diagnostic for that condition.

## Why it matters

### Facts

There are three separate steps in the packages.

| First observed in this series | Code change |
| --- | --- |
| `26.9.34.2000` | The shared library contains the resolver and the configuration factory |
| `26.10.26.2000` | EPM service configuration starts calling that factory |
| `26.10.28.2000` | The resolver adds `RXP` and `EXP` |

The EPM service method that calls the factory matches the previous build. The shared library changes from `7.1.2.8` to `7.1.2.10`.

### Interpretation

If you only compared `EpmService.exe`, you would miss this change. The service passes the same input to the same factory. The shared library can now supply a value for two inputs that previously had no mapping. The existing production mapping stays the same.

## Changed components

### MSI/package

The package changes 113 files. Of these, 69 are managed files, 39 are native binaries and five are other files. The one method change belongs to `Microsoft.Management.Clients.Flighting.dll`, which is counted under dependencies in this tracker.

### Native libraries and notices

The `.text` sections differ for 22 native file entries. These include copies of `SignatureValidationLibrary.dll`, `dynpin_cxx.dll` and `RuleMgmtLibrary.dll`. The three `NOTICE-dynpin-cxx.txt` entries shrink from 464,331 to 456,764 bytes each. The two shell MSIX packages again differ only in their signature members. The 71 managed resource sections match.

### Payload refresh

| File | 26.10.27.2000 bytes | 26.10.28.2000 bytes |
| --- | --- | --- |
| `Microsoft.Management.Clients.Flighting.dll` | 56,120 | 56,120 |
| `EpmService.exe` | 380,792 | 380,792 |
| `SignatureValidationLibrary.dll` | 630,072 | 639,288 |
| `dynpin_cxx.dll` | 1,191,736 | 1,224,032 |
| `RuleMgmtLibrary.dll · AMD64` | 726,352 | 726,352 |
| `NOTICE-dynpin-cxx.txt` | 464,331 | 456,764 |

## Mermaid function flow

### How the shared factory resolves the environment filter

```mermaid
flowchart TD
    A["EPM reads the registration environment"] --> B["FlightConfigurationFactory creates the configuration"]
    B --> C{"Does the factory need to derive a filter?"}
    C -->|No| D["Keep the existing environment filter"]
    C -->|Yes| E["TryGetFilterValue checks the environment"]
    E -->|UsSec| F["Return RXP"]
    E -->|UsNat| G["Return EXP"]
    E -->|Other| H["Use the existing mapping logic"]
    F --> I["Add the environment filter"]
    G --> I
    H -->|Mapped| I
    H -->|Unmapped| J["Log the missing mapping"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class C check
    class B,E,F,G,H action
    class D,I result
    class J skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `FlightEnvironmentFilterResolver::TryGetFilterValue` | 162 | 192 |
| `FlightConfigurationFactory::Create` | 390 | 390 |
| `FlightingFactory::GetFlightConfiguration` | 107 | 107 |
| `PrivilegeWorker::ProcessMessageCore` | 1,185 | 1,185 |

In both packages, `IntuneCloudEnvironment` in `Microsoft.Management.Clients.Common.Base.dll` defines `UsSec` as 14 and `UsNat` as 15. The resolver in the earlier library has no matching return branches for those values. The new library pairs 14 with `RXP` and 15 with `EXP`. The 390 byte factory overload calls the resolver and consumes the returned filter value.

Matching rows by primary key across 27 MSI tables gives 136 changes. Each of the three upgrade ranges has a new key, so the count includes three removed keys and three added keys.

`CustomAction` 5 · `File` 113 · `MsiFileHash` 8 · `Property` 2 · `Registry` 2 · `Upgrade` 6.

Managed method bodies across 106 assemblies per build total 102,336 in each build. The EPM subset accounts for 7,031 in each build. Methods match by MSI file key, type, name and signature. A signature change counts as a removal and an addition. The counts include generated methods and each packaged copy of a library.

<details>
<summary>MSI hashes calculated from the packages</summary>

`26.10.27.2000`  
`17E1DCC9B303B0FA812484DA1DB4B3EDA6637146E5469292F647BF0FCDC74F99`

`26.10.28.2000`  
`9FE7DF5F96AB2EE94CF0F74495EFC14D670B12AB549A4711C964E40E6497CFEF`

</details>

## Uncertainty

The values are copied from the package. They do not establish that a feature is enabled, that a service endpoint changed or that a cloud is generally available. The managed method count covers .NET bodies only. The purpose of each native code change remains unverified.
