Welcome to the PasswordFilter wiki!

# Installation Instructions

The installation of a corrupted or malicious Password Filter DLL poses a high security risk. [MITRE ATT&CK](https://attack.mitre.org/techniques/T1174/) lists it as an attack technique to
> harvest credentials from local computers and/or entire domains.

For improved security, the maintainer therefore recommends that the compilation (and a preceding verification of the source code) be done by the user.

For users not able to build the installer on their own, the maintainer provides pre-built and cryptographically signed installers. Eventhough the verification of these installers is not mandatory, it is **highly** recommended in order to ensure that the binaries have not been subject to modification.

**Note:** Verification should be done every time a new version of PasswordFilter is installed.

## Installation from source

### Requirements

- [Microsoft Visual Studio (Community)](https://visualstudio.microsoft.com/downloads/) (including `Desktop development with C++`)
- [WiX Toolset (+ WiX Toolset Visual Studio Extension)](http://wixtoolset.org/releases/)

### Instructions

1. Download the source code by cloning the [repository](https://github.com/Inperpetuammemoriam/PasswordFilter.git) and checking out the latest release, or by downloading an [archive](https://github.com/Inperpetuammemoriam/PasswordFilter/releases/latest) bundling the source code of the latest release and extracting it.
1. Open Microsoft Visual Studio by double-clicking the solution file `PasswordFilter.sln`.
1. Select `Release` from the [Solution Configurations](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-set-debug-and-release-configurations?view=vs-2017) list.
1. Select the appropriate platform from the [Active solution platform](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-configure-projects-to-target-platforms?view=vs-2017) list.
1. [Build](https://docs.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio?view=vs-2017) the solution under `Build > Build Solution`. The location of the generated MSI installer is dependent on the previously selected platform:
   - **x86:** `MSI\bin\Release\PasswordFilter.msi`
   - **x64:** `MSI\bin\x64\Release\PasswordFilter.msi`
1. Download the appropriate installer of the [Microsoft Visual C++](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) version used for building the solution.
1. Install Microsoft Visual C++.
1. Install PasswordFilter.
1. Configure the filters using the registry keys under `HKEY_LOCAL_MACHINE\SOFTWARE\PS0\PasswordFilter`.
1. Reboot.

## Installation using the pre-built installer

### Requirements

- [Gpg4win](https://gpg4win.org/)
- The maintainer's [public key](https://github.com/Inperpetuammemoriam.gpg) (Fingerprint: `B477 2304 E5EB FD84 706D E9E1 A788 85A0 7467 6C4D`) needs to be imported.

### Instructions

1. Download the [latest release](https://github.com/Inperpetuammemoriam/PasswordFilter/releases/latest) of the appropriate installer.
1. Download the SHA-256 checksum.
1. Download the signature.
1. Download the appropriate installer of the required [Microsoft Visual C++](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) version.
1. Install Microsoft Visual C++.
1. Verify the checksum.
1. Verify the signature.
1. Install PasswordFilter.
1. Configure the filters using the registry keys under `HKEY_LOCAL_MACHINE\SOFTWARE\PS0\PasswordFilter`.
1. Reboot.