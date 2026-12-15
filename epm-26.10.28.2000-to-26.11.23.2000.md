# Endpoint Privilege Management release notes

`26.10.28.2000` → `26.11.23.2000`

## Summary

Where does the publisher name in the EPM consent window come from?

In `26.10.28.2000`, the consent window looked up the publisher from the target file. In `26.11.23.2000`, the EPM service can pass the publisher name to the window. For a support request, the window can also read the publisher from the signed request itself.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.10.28.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.10.28.2000/EPMAgent.msi) | 2026-10-30 | 11,714,560 | `{DDB6DDDD-0B06-4549-90AD-790FCC003145}` |
| [26.11.23.2000](https://epmagent.manage.microsoft.com/epmagentpeeus/epmagentmsi/26.11.23.2000/EPMAgent.msi) | 2026-11-04 | 11,714,560 | `{FCB7F8FE-DE55-4EC8-A8D4-DFBCD1DA34FC}` |

The UpgradeCode is `{28ED5284-6E68-4F63-BD81-D0323F7BEC9E}`.

| Change since 26.10.28.2000 | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 79 | 0 | 0 |
| EPM methods | 34 | 55 | 13 |
| All managed methods including EPM | 59 | 100 | 32 |

Both packages contain 180 files. 101 files match byte for byte. All five installer sequence tables match. Only the version text changes in five of the 52 custom actions.

### Main code/data change

#### The normal consent window

`PrivilegeWorker::LaunchEpmConsentUI` now calls `GetApplicationDetails` before it prepares the consent data. The service copies the publisher name into the same shared data structure that carries the file path. If the name is blank, the service supplies `UnknownPublisher`.

`TargetInfo` reads that name and passes it to `LoadTargetDetails`. The new overload uses the supplied string when present. It still calls the certificate utility when the argument is null.

#### The support request window

The previous `ConsentViewModel` retrieved the file path from a signed request. The new code obtains the signed payload, reads its `Application` object and passes that object to `TargetInfo`. The target now has both the file information and the recorded publisher name.

#### File details and elevation events

The earlier `GetApplicationDetails` method made separate calls for the file hash, encoded certificate chain and publisher name. The new path opens the file and uses the open file for the hash and publisher details. `GetVerifiedPublisherDetails` can return a name and encoded certificate information together.

`EpmEventMessenger::EmitElevationEvent` now checks for the verified publisher interface. The event path retains calls to the older utility methods as well.

## Why it matters

### Facts

| Path | Previous build | Current build |
| --- | --- | --- |
| Service to consent UI | Pass the file path | Pass the path and publisher name |
| Support request | Extract the application path | Read the `Application` object and use its publisher |
| Target details | Ask the certificate utility for a name | Use a supplied name, with the utility available for a null input |
| File information | Separate publisher and certificate calls | A helper can return both from the open file |

The value `UnknownPublisher` appears in the application and service paths. It is an internal value. The final localized text shown on a device was not observed.

### Interpretation

If the name shown in a consent prompt differs from what you see when you inspect a file later, first identify which prompt you are looking at. The support request can carry a publisher value that was already recorded. A new lookup of the file does not establish which value the prompt received.

The useful distinction for troubleshooting is when the name was collected and where the window read it. This comparison does not establish a change to the elevation decision.

## Changed components

### MSI/package

The two MSIs are exactly 11,714,560 bytes each. Their SHA256 values and product codes differ. `EpmService.exe`, `EpmCommon.dll` and `EpmConsentUI.exe` advance from `6.2610.28.2000` to `6.2611.23.2000`.

### Publisher handling

The four packaged copies of `EpmCommon.dll` match each other within each build. Each copy contributes the same seven modified, twelve added and two removed methods to the comparison. The EPM service has one modified managed body, the consent launch method. The consent UI adds two `TargetInfo` constructors and an overload of `LoadTargetDetails`.

### Other changes

`Microsoft.Identity.Client.dll` moves from `4.88.0.0` to `4.90.0.0`. Both architecture copies of `EpmSecureCred.exe` have differences in their native code sections. The two driver binaries, the language resources and the shell package manifests match the previous build.

### Payload refresh

| File | 26.10.28.2000 bytes | 26.11.23.2000 bytes |
| --- | --- | --- |
| `EpmService.exe` | 380,792 | 381,264 |
| `EpmCommon.dll` | 416,592 | 419,152 |
| `EpmConsentUI.exe` | 293,712 | 294,224 |
| `Microsoft.Identity.Client.dll` | 1,291,544 | 1,297,720 |
| `EpmSecureCred.exe · AMD64` | 367,952 | 367,952 |
| `EpmSecureCred.exe · ARM64` | 376,144 | 376,144 |

## Mermaid function flow

### 1. How the service supplies the publisher to the consent window

```mermaid
flowchart TD
    A["LaunchEpmConsentUI requests application details"] --> B["Open the target file"]
    B --> C["Read the file hash and publisher details"]
    C --> D{"Publisher name available?"}
    D -->|Yes| E["Use the returned name"]
    D -->|No| F["Use UnknownPublisher"]
    E --> G["Copy the path and name into shared data"]
    F --> G
    G --> H["TargetInfo reads the publisher name"]
    H --> I["LoadTargetDetails uses the supplied name"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    class A start
    class D check
    class B,C,E,F,G,H action
    class I result
```

### 2. How the support request window gets the publisher

```mermaid
flowchart TD
    A["ConsentViewModel gets the signed request"] --> B["Read the Application object from the payload"]
    B --> C["TargetInfo builds the application path"]
    C --> D{"Does the request include a publisher name?"}
    D -->|Yes| E["Read ApplicationDetail.PublisherName"]
    D -->|No| F["Use UnknownPublisher"]
    E --> G["Pass the name to LoadTargetDetails"]
    F --> G
    G --> H["Populate the target details for the prompt"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    class A start
    class D check
    class B,C,E,F,G action
    class H result
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `PrivilegeWorker::LaunchEpmConsentUI` | 1,046 | 1,217 |
| `FileUtility::GetApplicationDetails` | 303 | 341 |
| `ElevationDataMemoryManager::CopyPublisherNameToStruct` | Absent | 126 |
| `ElevationDataMemoryManager::GetPublisherNameFromStruct` | Absent | 78 |
| `TargetInfo::GetPublisherName` | Absent | 37 |
| `TargetInfo::LoadTargetDetails` | 228 | 233 |
| `EpmEventMessenger::EmitElevationEvent` | 1,010 | 1,069 |

The launch method in the table is the overload that takes a request context. In `EpmConsentUI.exe`, the old 228 byte `LoadTargetDetails` becomes an 8 byte forwarding method. The 233 byte overload contains the new logic. The table pairs the two implementations by purpose.

The signed request path uses `IEpmServiceCommunicator::GetSignedRequest`, `SignedElevationRequest.SignedPayload` and `ElevationRequestEntry.Application`. That is a separate source of publisher information from the shared data used for the normal prompt.

Matching rows by primary key across 27 MSI tables gives 95 changes. Each of the three upgrade ranges has a new key, so the count includes three removed keys and three added keys.

`CustomAction` 5 · `File` 78 · `MsiFileHash` 2 · `Property` 2 · `Registry` 2 · `Upgrade` 6.

Managed method bodies across 106 assemblies per build total 102,336 → 102,404. The EPM subset accounts for 7,031 → 7,073. Methods match by MSI file key, type, name and signature. A signature change counts as a removal and an addition. The counts include generated methods and each packaged copy of a library.

<details>
<summary>MSI hashes calculated from the packages</summary>

`26.10.28.2000`  
`9FE7DF5F96AB2EE94CF0F74495EFC14D670B12AB549A4711C964E40E6497CFEF`

`26.11.23.2000`  
`99FD995C7AC5644B610B4161F8D5152DB7EB831E5CE5DD08BB013389BF078279`

</details>

## Uncertainty

The installer does not show what a particular user saw. The earlier certificate lookup still exists for callers without a supplied value. No live elevation request or tenant policy was tested, and the package alone does not establish Microsoft’s reason for the change.
