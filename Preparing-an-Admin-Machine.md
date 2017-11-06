In order to use SPConfiStructurer you need to make sure you have all the necessary PowerShell modules installed.
# AzureRM Module
## Checking the Current Version of Module
To find out your currently installed version run following PowerShell command:

`Get-Module -List AzureRM*`

SPConfStructor is tested with AzureRm.Compute version 3.4.1.

![image](https://user-images.githubusercontent.com/11289124/30335910-37d11d58-97ec-11e7-9f66-39bd1f32c36a.png)

## Updating AzureRm Module Version
If a previous module version installed, run following command:

`Get-Module "azurerm*" -List | Uninstall-Module`

After that you can install the newest version by running following command:

`Install-Module -Name AzureRM -Force`

This might take more than ten minutes.

You may receive following error:
```
PS C:\WINDOWS\system32> Get-Module "azurerm*" -List | Uninstall-Module
WARNING: The version '3.3.1' of module 'AzureRM.Compute' is currently in use. Retry the operation after closing the applications.
PackageManagement\Uninstall-Package : Module 'AzureRM.Compute' is in currently in use or you don't have the required permissions.
At C:\Program Files\WindowsPowerShell\Modules\PowerShellGet\1.0.0.1\PSModule.psm1:2194 char:21
+ ...        $null = PackageManagement\Uninstall-Package @PSBoundParameters
+                    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (Microsoft.Power...ninstallPackage:UninstallPackage) [Uninstall-Package], Exception
    + FullyQualifiedErrorId : ModuleIsInUse,Uninstall-Package,Microsoft.PowerShell.PackageManagement.Cmdlets.UninstallPackage
```
In this case please close PS consoles and Visual Studio instances that might use PowerShell console and then try to run the command again.
## Installing only necessary modules
If no Azure modules installed, feel free to install only minimally necessary:
```
Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
Install-Module -Name AzureRm.Resources -Force
Install-Module -Name AzureRm.Network -Force
Install-Module -Name AzureRM.Storage -Force
Install-Module -Name AzureRM.Compute -Force
```
# DSC modules
In order to compile DSC configurations, install following modules on your admin machine:
```
Install-Module -Name xRemoteDesktopAdmin -Force
Install-Module -Name xPSDesiredStateConfiguration -Force
Install-Module -Name xActiveDirectory -Force
Install-Module -Name xSystemSecurity -Force
Install-Module -Name xDSCDomainJoin -Force
Install-Module -Name xNetworking -Force
Install-Module -Name xStorage -Force
Install-Module -Name cAzureStorage -Force
Install-Module -Name xSQLServer -Force
Install-Module -Name xPendingReboot -Force
Install-Module -Name xWindowsUpdate -Force
Install-Module -Name xCredSSP -Force
Install-Module -Name SharePointDSC -Force
Install-Module -Name xWebAdministration -Force
Install-Module -Name cChoco -Force
```
# Chocolatey
Install chocolatey:
```
Set-ExecutionPolicy Bypass -Force;
iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

# Visual Studio Code
Install it: `choco install -y visualstudiocode`

# Git
Install it: `choco install -y git`

# Entire script
```
Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
Install-Module -Name AzureRm.Resources -Force
Install-Module -Name AzureRm.Network -Force
Install-Module -Name AzureRM.Storage -Force
Install-Module -Name AzureRM.Compute -Force
Install-Module -Name xRemoteDesktopAdmin -Force
Install-Module -Name xPSDesiredStateConfiguration -Force
Install-Module -Name xActiveDirectory -Force
Install-Module -Name xSystemSecurity -Force
Install-Module -Name xDSCDomainJoin -Force
Install-Module -Name xNetworking -Force
Install-Module -Name xStorage -Force
Install-Module -Name cAzureStorage -Force
Install-Module -Name xSQLServer -Force
Install-Module -Name xPendingReboot -Force
Install-Module -Name xWindowsUpdate -Force
Install-Module -Name xCredSSP -Force
Install-Module -Name SharePointDSC -Force
Install-Module -Name xWebAdministration -Force
Install-Module -Name cChoco -Force
Set-ExecutionPolicy Bypass -Force;
iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
choco install -y visualstudiocode
choco install -y git
```
