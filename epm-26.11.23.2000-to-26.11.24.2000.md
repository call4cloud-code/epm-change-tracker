# Endpoint Privilege Management release notes

`26.11.23.2000` → `26.11.24.2000`

## Summary

Did Microsoft update the EPM driver in `26.11.24.2000`?

Both installers ship exactly the same driver files for AMD64 and ARM64. **What changed is the command the MSI uses to install the driver.**

The new MSI calls PnPUtil with `/add-driver` and `/install`. It uses that command in two places. The first is a fresh installation or upgrade. The second is when Windows Installer has to put the driver back during an uninstall rollback.

## What changed

### Facts

| MSI ProductVersion | MSI created UTC | MSI bytes | ProductCode |
| --- | --- | ---: | --- |
| `26.11.23.2000` | 3 Nov 2026 23:50:30 | 11,714,560 | `{FCB7F8FE-DE55-4EC8-A8D4-DFBCD1DA34FC}` |
| `26.11.24.2000` | 17 Dec 2026 03:11:12 | 11,710,464 | `{880D7322-1795-47DB-BD07-47122A6DD9F8}` |

Both packages use UpgradeCode `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`. The timestamps come from the MSI Summary Information stream. Tenant rollout dates are unknown.

| Change since 26.11.23.2000 | Modified | Added | Removed |
| --- | ---: | ---: | ---: |
| Payload files by SHA256 | 77 | 0 | 0 |
| MSI custom actions | 7 | 0 | 0 |
| EPM managed methods | 0 | 0 | 0 |
| All managed methods including EPM | 0 | 0 | 0 |

Both packages contain 180 files. Of those, 103 match byte for byte. Five of the seven changed custom actions only update the version in the MSI log. The other two change the PnPUtil command.

### Main installer change

The `Target` field in both `InstallInf1` and `Inf1RollbackUninstall` changed.

**26.11.23.2000**

```text
"[WindowsFolder]System32\pnputil.exe" -f -i -a "[InfInstallationPath]"
```

**26.11.24.2000**

```text
"[WindowsFolder]System32\pnputil.exe" /add-driver "[InfInstallationPath]" /install
```

The MSI still selects the correct `MEMEPMAgent.inf` for the device architecture. PnPUtil adds the package to the Windows Driver Store and requests installation on matching devices. A separate action, `LoadEPMDrv`, still calls `fltmc.exe load MEMEPMAgent` to load the minifilter.

Microsoft maps the legacy `-a` and `-i` options to `/add-driver` and `/install`. Its [PnPUtil command reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax#legacy-command-mapping) lists `-f` with driver deletion. The old command line alone does not establish that EPM previously forced a driver installation.

## Why it matters

### Facts

| Scenario | MSI action | What changed in 26.11.24.2000 |
| --- | --- | --- |
| Fresh install or upgrade | `InstallInf1` | Uses the new PnPUtil command |
| Restore the driver during uninstall rollback | `Inf1RollbackUninstall` | Uses the same new command |
| Remove the driver during a normal uninstall | `UninstallInf` | Still uses `pnputil.exe -d` |
| Undo driver installation after a failed install | `RollbackInf` | Still uses `pnputil.exe -d` |
| Load or unload the minifilter | `LoadEPMDrv` and `UnLoadEPMDrv` | Same Filter Manager commands |

The two rollback actions have similar names but do opposite jobs. `RollbackInf` removes the package when an installation rolls back. `Inf1RollbackUninstall` adds it back when an uninstall rolls back. Only the second command changed.

### Interpretation

If Intune reports a successful EPM agent installation but the driver appears to be missing, check the driver separately.

Both versions tell Windows Installer to wait for PnPUtil and continue regardless of its exit code. The action that loads the filter uses the same setting. **A successful MSI result alone cannot confirm that Windows installed and loaded the driver.**

1. In the verbose MSI log, look for `InstallInf1` and `LoadEPMDrv` to see which actions ran.
2. In `%SystemRoot%\INF\setupapi.dev.log`, search for `MEMEPMAgent.inf` around the same time to check what Windows recorded.
3. From an elevated command prompt, run `fltmc filters` and look for `MEMEPMAgent` to check whether the filter is currently loaded.

## Changed components

### Driver package

The SYS, INF and CAT files match byte for byte between releases on each architecture. The INF version and the driver binary version are separate values.

| Architecture | INF DriverVer in both builds | SYS file version in both builds | SYS bytes |
| --- | --- | --- | ---: |
| AMD64 | `07/31/2025,14.35.20.662` | `6.2508.22.2000` | 131,736 |
| ARM64 | `09/30/2024,15.45.37.346` | `6.2410.41.1001` | 109,744 |

### Agent and consent UI

The EPM service, common library and consent UI advance from `6.2611.23.2000` to `6.2611.24.2000`. Their managed instructions match. The publisher handling and the file hash check after consent were already present in `26.11.23.2000`.

### Payload refresh

| Files with a different SHA256 | Count | What matched |
| --- | ---: | --- |
| Language DLLs | 44 | Embedded language resources |
| Native binaries | 17 | Executable `.text` sections |
| Other managed binaries | 14 | Managed method instructions |
| Shell extension MSIX packages | 2 | All entries except `AppxSignature.p7x` |

## Mermaid function flow

### 1. How the MSI installs and loads the EPM driver

```mermaid
flowchart TD
    A["Fresh install or upgrade"] --> B{"Architecture?"}
    B -->|AMD64| C["Select AMD64 INF"]
    B -->|ARM64| D["Select ARM64 INF"]
    C --> E["Set InfInstallationPath"]
    D --> E
    E --> F["InstallInf1 runs PnPUtil"]
    F --> G["LoadEPMDrv requests a filter load"]
    G --> H["MSI continues"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef changed fill:#E0F5EF,stroke:#268271,color:#114D42
    class A start
    class B check
    class C,D,E,G,H action
    class F changed
```

### 2. Which rollback command changed?

```mermaid
flowchart TD
    A{"What is rolling back?"} -->|Installation| B["Undo driver installation"]
    A -->|Uninstall| C["Restore the removed driver"]
    B --> D["RollbackInf"]
    C --> E["Inf1RollbackUninstall"]
    D --> F["Same removal command"]
    E --> G["New PnPUtil install command"]

    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef changed fill:#E0F5EF,stroke:#268271,color:#114D42
    class A check
    class B,C,D,E,F action
    class G changed
```

## Evidence

### Windows Installer actions

All five sequence tables match. The following entries come from `InstallExecuteSequence` and `CustomAction` in both packages.

| Sequence | Action | Type | Scheduled when | Command changed |
| ---: | --- | ---: | --- | --- |
| 1513 | `Inf1RollbackUninstall` | 1378 | Full removal, rollback only | Yes |
| 1514 | `UninstallInf` | 1122 | Full removal | No |
| 6109 | `RollbackInf` | 1378 | Install or upgrade, rollback only | No |
| 6110 | `InstallInf1` | 1122 | Install or upgrade | Yes |
| 6112 | `LoadEPMDrv` | 1122 | Install or upgrade | No |

Both action types include `0x40`, the Windows Installer flag that ignores the process exit code. Type `1378` also includes the rollback flag `0x100`. Windows Installer schedules a rollback action before the operation it reverses and executes it only during rollback.

<details>
<summary>MSI tables and embedded certificate</summary>

Matching rows by primary key across 27 tables gives 96 differences. The counts are `CustomAction` 7, `File` 77, `MsiFileHash` 2, `Property` 2, `Registry` 2 and `Upgrade` 6. The three upgrade ranges each contribute one removed key and one added key.

The two registry rows update `ProductVersion` under `HKLM\SOFTWARE\Microsoft\EPMAgent`. The two `MsiFileHash` rows belong to the shell extension packages.

The `Binary` table entry keeps the same name, but the embedded certificate stream `Binary.AgentProdCertFile1` changes from 904 to 896 bytes. Both certificates have a subject beginning with `WDKTestCert`. This stream is separate from the MSI signing certificate and the six driver files. No custom action in either MSI directly references the stream by name.

</details>

<details>
<summary>Managed method comparison</summary>

Both packages contain 106 managed assemblies with 102,404 method bodies, including 7,073 in the EPM subset. The comparison matches methods by MSI file key, declaring type, name and signature, then compares instructions after resolving metadata references. Counts include each packaged copy of a library.

| Method | 26.11.23.2000 IL bytes | 26.11.24.2000 IL bytes |
| --- | ---: | ---: |
| `PrivilegeWorker::LaunchEpmConsentUI` with request context | 1,217 | 1,217 |
| `FileUtility::GetApplicationDetails` | 341 | 341 |
| `FileUtility::GetApplicationFileHash` | 34 | 34 |
| `TargetInfo::LoadTargetDetails` with publisher name | 233 | 233 |
| `EpmEventMessenger::EmitElevationEvent` | 1,069 | 1,069 |

</details>

<details>
<summary>SHA256 calculated from the supplied installers</summary>

`EPMAgent-26.11.23.2000.msi`

`99FD995C7AC5644B610B4161F8D5152DB7EB831E5CE5DD08BB013389BF078279`

`EPMAgent-26.11.24.2000.msi`

`239E231AAFC496D3B90E0127FCDDCCE74FA32E672B48760384260EA891E3E7B8`

</details>

### Microsoft references

Checked on 22 December 2026.

* [PnPUtil command syntax and legacy options](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
* [Custom action return processing](https://learn.microsoft.com/en-us/windows/win32/msi/custom-action-return-processing-options) and [rollback custom actions](https://learn.microsoft.com/en-us/windows/win32/msi/rollback-custom-actions)
* [SetupAPI device installation log](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/setupapi-device-installation-log-entries) and [minifilter tools](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/development-and-testing-tools)

## Uncertainty

This comparison covers the two supplied MSIs. No installation, upgrade or rollback was run on a Windows device. The packages alone cannot establish why Microsoft changed the command or whether it fixes a particular installation error.
