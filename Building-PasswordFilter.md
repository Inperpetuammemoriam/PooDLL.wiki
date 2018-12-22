# Building Requirements

- [Microsoft Visual Studio (Community)](https://visualstudio.microsoft.com/downloads/) (including `Desktop development with C++`)
- [WiX Toolset (+ WiX Toolset Visual Studio Extension)](http://wixtoolset.org/releases/)

# Building Instructions

1. Download the source code by cloning the [repository](https://github.com/Inperpetuammemoriam/PasswordFilter.git) or by downloading the [archive](https://github.com/Inperpetuammemoriam/PasswordFilter/archive/master.zip) bundling the source code of the latest commit on the `master` branch.
1. Open Microsoft Visual Studio by double-clicking the solution file `PasswordFilter.sln`.
1. Select `Release` from the [Solution Configurations](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-set-debug-and-release-configurations?view=vs-2017) list.
1. Select the appropriate platform from the [Active solution platform](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-configure-projects-to-target-platforms?view=vs-2017) list.
1. [Build](https://docs.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio?view=vs-2017) the solution under `Build > Build Solution`.

The location of the generated MSI installer is dependent on the previously selected platform:
- **x86:** `MSI\bin\Release\PasswordFilter.msi`
- **x64:** `MSI\bin\x64\Release\PasswordFilter.msi`

**Note:** The same version of [Microsoft Visual C++](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) used when building the installer will need to be installed on the target host.