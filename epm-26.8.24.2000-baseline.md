# Endpoint Privilege Management release notes

`26.8.24.2000` · **Baseline**

## Summary

When someone opens Network Settings through EPM, which executable shows the window?

In `26.8.24.2000`, `EpmService.exe` handles the elevation request. `EpmConsentUI.exe` can ask the user for confirmation. `EpmElevate.exe` contains separate windows for Network Settings and Time Sync. All three are already present in this baseline.

## What the baseline contains

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| `26.8.24.2000` | Unavailable | 11,718,656 | `{0C677F25-B29D-40BC-9F97-2F26D6E41EB1}` |

The UpgradeCode is `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`. The baseline `EPMAgent.msi` came from a separate saved copy. Its version comes from the MSI Property table. No blob date or original download URL was available for that copy. The MSI contains 177 payload files, 52 custom actions and 79 entries in `InstallExecuteSequence`.

### Service and user interface

The MSI registers the Microsoft EPM Agent Service as `MEMEPMSvc`. It runs under `LocalSystem` with automatic startup. `EpmService::OnStart` initializes EPM state and checks whether the client settings enable EPM.

`PrivilegeWorker::ProcessMessage` already contains paths for file requests, child process requests and system settings. In the system settings path, the service looks for a rule for the requested setting. The separate `EpmElevate.exe` program parses the requested settings and selects the window to display.

## Why it matters

### Facts

| Component | Role in this build |
| --- | --- |
| `EpmService.exe` | Processes the request and selects the elevation path |
| `EpmConsentUI.exe` | Builds the target details used in the consent window |
| `EpmElevate.exe` | Opens a single settings panel or a combined window |
| `EpmCommon.dll` | Supplies shared code for policy documents, file details and events |
| `EpmAdapter.dll` | Ships with the adapter registration files for each processor architecture |

`Program::CreateSinglePanelWindow` explicitly references Network Settings and Time Sync. `CreateSystemSettingsWindow` builds a `CombinedSettingsWindow` when the request contains multiple panels.

### Interpretation

A missing elevation prompt and a network adapter missing from the settings window lead to different checks. In the first case, start with the request and its selected path. In the second, the settings window has already opened, so adapter discovery in `EpmElevate.exe` is the more useful place to start.

## Components

### MSI/package

The package registers the elevation rules, client settings and global settings adapters. It includes separate AMD64 and ARM64 driver components.

The MSI version is `26.8.24.2000`. The service file version is `6.2608.24.2000`. The two `MEMEPMAgent.sys` files carry versions `6.2508.22.2000` for AMD64 and `6.2410.41.1001` for ARM64. Those three version numbers describe different parts of the installation.

### Payload

| File | 26.8.24.2000 bytes |
| --- | --- |
| `EpmService.exe` | 378,192 |
| `EpmConsentUI.exe` | 293,752 |
| `EpmElevate.exe` | 251,728 |
| `EpmCommon.dll` | 414,072 |
| `MEMEPMAgent.sys · AMD64` | 131,736 |
| `MEMEPMAgent.sys · ARM64` | 109,744 |

## Mermaid function flow

### How EPM chooses a settings window

```mermaid
flowchart TD
    A["EpmElevate starts with a settings request"] --> B["SystemSettingsParser reads the settings"]
    B --> C{"How many panels?"}
    C -->|Multiple| D["Open CombinedSettingsWindow"]
    C -->|One| E["CreateSinglePanelWindow"]
    E --> F{"Which setting?"}
    F -->|Network| G["Open Network Settings"]
    F -->|Time| H["Open Time Sync"]
    F -->|Unsupported| I["No window for this setting"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class C,F check
    class B,E action
    class D,G,H result
    class I skip
```

## Evidence

| Method | Current IL bytes |
| --- | --- |
| `EpmService::OnStart` | 602 |
| `PrivilegeWorker::ProcessMessage` | 1,124 |
| `PrivilegeWorker::HandleSystemSettingCase` | 267 |
| `Program::CreateSystemSettingsWindow` | 73 |
| `Program::CreateSinglePanelWindow` | 72 |

The service identity comes from `ServiceInstall`. The architecture conditions come from `Component`. The settings flow follows `Program::Main` and the two window factory methods in `EpmElevate.exe`. Both the single panel and combined panel paths are present before the first build in the uploaded ZIP.

The baseline covers 106 managed assemblies with 101,322 method bodies. The 56 EPM assembly entries account for 7,013 of these. The package also contains 42 native binaries and 29 other files.

<details>
<summary>MSI hashes calculated from the packages</summary>

`26.8.24.2000`  
`AF768D358B7F03DED1CCC023DFD9D775CAAC427BEE78237FF7C16785692F49D7`

</details>

## Uncertainty

This is the earliest complete EPM installer available for this comparison. It establishes which components already existed. It cannot establish when Microsoft first introduced them or which settings were available in a particular tenant.
