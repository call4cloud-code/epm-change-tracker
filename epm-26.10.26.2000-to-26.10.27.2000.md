# Endpoint Privilege Management release notes

`26.10.26.2000` → `26.10.27.2000`

## Summary

The service, the consent window and the settings app all carry a new file version. So what actually changed in `26.10.27.2000`?

The MSI has 77 files with different hashes. All 102,336 managed method bodies match the previous build. All 42 native `.text` sections match too. The clearest changes are in the version records and the signed packages.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.10.26.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.10.26.2000/EPMAgent.msi) | 2026-10-21 | 11,673,600 | `{F1B5BA65-B893-4173-9A12-09040D4EAC1F}` |
| [26.10.27.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.10.27.2000/EPMAgent.msi) | 2026-10-28 | 11,665,408 | `{C0BA7A6E-B08A-492C-9DB4-4A0D9BA43232}` |

The UpgradeCode is `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`.

| Change since 26.10.26.2000 | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 77 | 0 | 0 |
| EPM methods | 0 | 0 | 0 |
| All managed methods including EPM | 0 | 0 | 0 |

Both packages contain 180 files. 103 files match byte for byte. All five installer sequence tables match. Only the version text changes in five of the 52 custom actions.

### Main code/data change

The MSI updates `ProductVersion`, `ProductCode` and the version ranges used to detect related installations. Five installer messages now refer to `26.10.27.2000`.

Two registry entries also change. Both record `ProductVersion` under the EPM Agent key. The MSI ties one to the AMD64 driver component and the other to the ARM64 component. The matching architecture determines which component applies.

## Why it matters

### Facts

| File group | Different file hashes | Result of the deeper check |
| --- | --- | --- |
| Managed assemblies | 58 | No managed method changes |
| Native binaries | 17 | All 17 executable code sections match |
| Shell extension MSIX packages | 2 | Only `AppxSignature.p7x` differs inside each package |

The 71 nonempty managed resource sections also match, including all 44 localized UI assemblies. The two shell manifests still declare `Microsoft.EpmShellExtension` version `1.0.0.0`.

### Interpretation

The installed agent version can advance even though the driver stays the same. If an issue appears after this update, compare policy and client logs from the two runs before attributing it to a new elevation rule or consent dialog.

## Changed components

### MSI/package

The installer writes `HKLM\SOFTWARE\Microsoft\EPMAgent\ProductVersion` through the applicable driver component. The actual `MEMEPMAgent.sys` bytes are identical for each architecture across the two packages. The embedded `AgentProdCertFile1` stream changes separately from the installed payload.

### Support approval and System Settings

The HTTP status helper, path sanitization code and network adapter cleanup from `26.10.26.2000` are still present. Their method bodies match. The diagram shows the MSI install path common to both builds, with the version that this package records.

### Payload refresh

| File | 26.10.26.2000 bytes | 26.10.27.2000 bytes |
| --- | --- | --- |
| `EpmService.exe` | 380,792 | 380,792 |
| `EpmConsentUI.exe` | 293,752 | 293,712 |
| `EpmElevate.exe` | 252,280 | 252,240 |
| `MEMEPMAgent.sys · AMD64` | 131,736 | 131,736 |
| `MEMEPMAgent.sys · ARM64` | 109,744 | 109,744 |
| `EpmShellExtension.msix · AMD64` | 9,399 | 9,373 |

## Mermaid function flow

### How the MSI records the new version on a fresh install or upgrade

```mermaid
flowchart TD
    A["FindRelatedProducts checks the UpgradeCode"] --> B{"Which related version was found?"}
    B -->|Same or newer| C["Block this installation through LaunchConditions"]
    B -->|Older| D["Schedule removal of the earlier product"]
    B -->|None| E["Continue with a fresh installation"]
    D --> F["Evaluate the component conditions"]
    E --> F
    F --> G{"Processor architecture?"}
    G -->|AMD64| H["Select the AMD64 driver component"]
    G -->|ARM64| I["Select the ARM64 driver component"]
    H --> J["Record ProductVersion 26.10.27.2000"]
    I --> J

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class B,G check
    class D,E,F,H,I action
    class J result
    class C skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `PrivilegeWorker::ProcessMessage` | 337 | 337 |
| `PrivilegeWorker::ProcessMessageCore` | 1,185 | 1,185 |
| `SupportApproveConnection::IsSuccessfulHttpStatusCode` | 19 | 19 |
| `NetworkAdapterHandler::GetAdaptersFromWMI` | 938 | 938 |
| `TelemetryHelper::SanitizeExceptionMessage` | 138 | 138 |

`InstallExecuteSequence` places `FindRelatedProducts` at 25, `LaunchConditions` at 100, `RemoveExistingProducts` at 1503 and `WriteRegistryValues` at 5000. The duplicate and newer version checks have an exception for an already installed product. The diagram excludes maintenance mode.

The MSIX comparison checks the extracted manifest, block map, content types and signature. Only the signature member differs on both architectures.

Matching rows by primary key across 27 MSI tables gives 92 changes. Each of the three upgrade ranges has a new key, so the count includes three removed keys and three added keys.

`CustomAction` 5 · `File` 75 · `MsiFileHash` 2 · `Property` 2 · `Registry` 2 · `Upgrade` 6.

Managed method bodies across 106 assemblies per build total 102,336 in each build. The EPM subset accounts for 7,031 in each build. Methods match by MSI file key, type, name and signature. A signature change counts as a removal and an addition. The counts include generated methods and each packaged copy of a library.

<details>
<summary>MSI hashes calculated from the packages</summary>

`26.10.26.2000`  
`6914ECF5B47F009A28CBE3DC0B1FA27E30087C2DA52CFC982BBF90C4C4520AAA`

`26.10.27.2000`  
`17E1DCC9B303B0FA812484DA1DB4B3EDA6637146E5469292F647BF0FCDC74F99`

</details>

## Uncertainty

There is no evidence here of a new managed feature. The native code comparison covers the `.text` sections. It does not rule out changes to data, build metadata or configuration supplied to the device. The reason Microsoft shipped this build is unknown.
