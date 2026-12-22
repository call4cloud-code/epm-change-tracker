# Endpoint Privilege Management release notes

`26.10.28.2000` → `26.11.23.2000`

## Summary

You approve an elevation request in the EPM consent window. What happens if the file changed while that window was open?

In `26.11.23.2000`, the EPM service calculates the file hash before it opens the prompt. After consent succeeds, the service calculates the hash again. **If the hashes differ, EPM logs an error and stops the request.**

The service also passes the publisher name to the consent window. For a support request, the window reads the publisher recorded in the signed request.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | ---: | --- |
| [26.10.28.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.10.28.2000/EPMAgent.msi) | 30 Oct 2026 | 11,714,560 | `{DDB6DDDD-0B06-4549-90AD-790FCC003145}` |
| [26.11.23.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.11.23.2000/EPMAgent.msi) | 4 Nov 2026 | 11,714,560 | `{FCB7F8FE-DE55-4EC8-A8D4-DFBCD1DA34FC}` |

Both packages use UpgradeCode `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`. The dates and download links come from the supplied `metadata.json` files. Tenant rollout dates are unknown.

| Change since 26.10.28.2000 | Modified | Added | Removed |
| --- | ---: | ---: | ---: |
| Payload files by SHA256 | 79 | 0 | 0 |
| EPM methods | 34 | 55 | 13 |
| All managed methods including EPM | 59 | 100 | 32 |

Both installers contain 180 files. Of those, 101 match byte for byte.

### Main code changes

#### Before the consent window opens

In the previous build, the service passed the file path to `EpmConsentUI.exe`. The window used that path to look up the publisher.

In the new build, `PrivilegeWorker::LaunchEpmConsentUI` first calls `FileUtility::GetApplicationDetails`. EPM opens the file and uses the same open file handle to calculate its SHA256 hash and retrieve publisher details.

The service keeps the hash in `ApplicationDetail.FileHash`. It copies the path and publisher name into `ElevationData` for the consent window. If the name is blank, it supplies `UnknownPublisher`.

#### After the user gives consent

Once the consent window returns success and any required justification passes validation, the service reads the file at the requested path again. It compares the new SHA256 hash with the one it collected before opening the window.

If the hashes match, the consent method returns normally. If they differ, the service writes an error and throws `EpmElevationException` with `0x80004005`. The previous version of this method returned without recalculating the hash.

#### When the user opens a support request

The previous `ConsentViewModel` extracted the file path from the signed request. The new version passes the full `Application` object from the signed payload to `TargetInfo`. That object contains the file path, file name and publisher name.

The window still checks that the target file exists. It uses the publisher stored in the request, or `UnknownPublisher` if that field is blank. The certificate lookup remains available to callers that pass a null publisher to `LoadTargetDetails`.

## Why it matters

### Facts

| Step | 26.10.28.2000 | 26.11.23.2000 |
| --- | --- | --- |
| Standard consent prompt | The UI looks up the publisher from the file path | The service supplies the publisher with the path |
| After successful consent | The launch method returns after any required justification check | The service also compares the file hashes and stops on a mismatch |
| Support request | The UI extracts the path and looks up the publisher | The UI uses the publisher recorded in the signed request |

### Interpretation

If a user approves the prompt but the app fails to start, search the EPM service log for this text.

```text
The target file changed after Consent UI displayed its verified identity.
```

The message continues with the target path. It identifies the hash comparison that failed. The error code `0x80004005` alone is too general to identify the cause.

For a publisher discrepancy, first check which prompt the user saw. A fresh certificate lookup tells you about the file on disk now. The support request can contain a publisher name collected earlier.

## Changed components

### MSI and package

All five installer sequence tables match. The service installation and service control entries also match. Five of the 52 custom actions change only the version number in their log messages.

Both architecture entries update `ProductVersion` under `HKLM\SOFTWARE\Microsoft\EPMAgent`. The AMD64 and ARM64 driver files, catalogs and INF files match byte for byte.

### Service, consent UI and shared library

Only one managed method changed in `EpmService.exe`, the overload of `LaunchEpmConsentUI` that accepts a request context. The consent UI adds two `TargetInfo` constructors and a new `LoadTargetDetails` overload.

The four copies of `EpmCommon.dll` are identical within each build. Each copy contributes seven modified, twelve added and two removed methods. The shared library also updates `EmitElevationEvent` to use the verified publisher interface when available. It retains the earlier calls for implementations without that interface.

### Other changes

Both Microsoft Identity Client libraries move from `4.88.0.0` to `4.90.0.0`. The native code section differs in both architecture versions of `EpmSecureCred.exe`. The comparison does not establish what changed in their runtime behavior.

All 44 language DLLs have different file hashes, but their embedded resources match. In both shell extension packages, only the contents of `AppxSignature.p7x` differ. The manifests match.

### Payload refresh

| File | 26.10.28.2000 bytes | 26.11.23.2000 bytes |
| --- | ---: | ---: |
| `EpmService.exe` | 380,792 | 381,264 |
| `EpmCommon.dll` | 416,592 | 419,152 |
| `EpmConsentUI.exe` | 293,712 | 294,224 |
| `Microsoft.Identity.Client.dll` | 1,291,544 | 1,297,720 |
| `Microsoft.Identity.Client.Broker.dll` | 74,008 | 74,552 |
| `EpmSecureCred.exe` AMD64 | 367,952 | 367,952 |
| `EpmSecureCred.exe` ARM64 | 376,144 | 376,144 |

## Mermaid function flow

### 1. What the service checks before and after consent

This flow follows a successful consent response through the file check.

```mermaid
flowchart TD
    A["Service reads publisher and hashes file"] --> B["Send path and publisher to the UI"]
    B --> C["User gives consent"]
    C --> D["Check any required justification"]
    D --> E["Hash the file again"]
    E --> F{"Hashes match?"}
    F -->|Yes| G["Return the consent result"]
    F -->|No| H["Log the change and stop"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef stop fill:#FDECEB,stroke:#C5554D,color:#772924
    class A start
    class B,C,D,E action
    class F check
    class G result
    class H stop
```

### 2. Where the consent window gets the publisher

```mermaid
flowchart TD
    A{"Which prompt?"} -->|Standard consent| B["Service reads publisher from file"]
    A -->|Support request| C["UI opens the signed request"]
    B --> D["Service puts name in ElevationData"]
    C --> E["UI reads Application.PublisherName"]
    D --> F["UI reads name from shared memory"]
    F --> G["LoadTargetDetails sets the publisher"]
    E --> G

    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    class A check
    class B,C,D,E,F action
    class G result
```

Both paths supply `UnknownPublisher` when the name is missing. This is the internal value. The localized wording on screen was not tested.

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | ---: | ---: |
| `PrivilegeWorker::LaunchEpmConsentUI` with request context | 1,046 | 1,217 |
| `FileUtility::GetApplicationDetails` | 303 | 341 |
| `FileUtility::GetApplicationFileHash` | Absent | 34 |
| `ElevationDataMemoryManager::CopyPublisherNameToStruct` | Absent | 126 |
| `ElevationDataMemoryManager::GetPublisherNameFromStruct` | Absent | 78 |
| `TargetInfo::GetPublisherName` | Absent | 37 |
| `TargetInfo::LoadTargetDetails` without arguments | 228 | 8 |
| `TargetInfo::LoadTargetDetails` with publisher name | Absent | 233 |
| `EpmEventMessenger::EmitElevationEvent` | 1,010 | 1,069 |

The original `LoadTargetDetails` method now passes null to the new overload. This explains why the older certificate lookup still exists.

The request context overload of `LaunchEpmConsentUI` is 1,046 IL bytes in all four earlier builds in the ZIP, from `26.9.34.2000` through `26.10.28.2000`. Only `26.11.23.2000` contains the second hash comparison and the file change message in that method.

<details>
<summary>Installer and method counts</summary>

Matching rows by primary key across 27 MSI tables gives 95 changes. The counts are `CustomAction` 5, `File` 78, `MsiFileHash` 2, `Property` 2, `Registry` 2 and `Upgrade` 6. The three upgrade ranges each contribute one removed key and one added key.

Why do 79 files have a different hash when only 78 rows changed in the MSI `File` table? `System.Reactive.dll` kept the same size, version and other file metadata. Its SHA256 changed. All 7,317 managed method bodies in that library match after resolving metadata references.

Each package contains 106 managed assemblies. The total number of managed method bodies changes from 102,336 to 102,404. The EPM subset changes from 7,031 to 7,073. Methods are matched by MSI file key, declaring type, name and signature. A signature change counts as a removal and an addition. Counts include generated methods and each packaged copy of a library.

</details>

<details>
<summary>MSI hashes calculated from the supplied packages</summary>

Both calculated SHA256 values match the accompanying metadata.

`26.10.28.2000`

`9FE7DF5F96AB2EE94CF0F74495EFC14D670B12AB549A4711C964E40E6497CFEF`

`26.11.23.2000`

`99FD995C7AC5644B610B4161F8D5152DB7EB831E5CE5DD08BB013389BF078279`

</details>

Microsoft Learn documents [HashAlgorithmType.Sha256](https://learn.microsoft.com/en-us/dotnet/api/system.security.authentication.hashalgorithmtype?view=netframework-4.8.1) as `32780` and [E_FAIL](https://learn.microsoft.com/en-us/windows/win32/seccrypto/common-hresult-values) as `0x80004005`. Both references were checked on 22 December 2026.

## Uncertainty

This comparison covers the two newest installers in the supplied archive. It establishes how this consent method handles a file change. It does not establish a change to Intune rule matching, the reason Microsoft made the change or the rollout date for a particular tenant. No live elevation request was run.
