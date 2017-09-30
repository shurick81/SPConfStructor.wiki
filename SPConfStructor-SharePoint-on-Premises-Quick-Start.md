# The shortest way to make SPConfStructor useful for your projects

1. Open your project folder in PowerShell console.
2. Run the script:

```
Install-Module -Name AzureRm.Resources -RequiredVersion 4.3.1
Install-Module -Name AzureRm.Network -RequiredVersion 4.3.1
Install-Module -Name AzureRM.Storage -RequiredVersion 3.3.1
Install-Module -Name AzureRM.Compute -RequiredVersion 3.3.1

Install-Module -Name xRemoteDesktopAdmin
Install-Module -Name xPSDesiredStateConfiguration
Install-Module -Name xActiveDirectory
Install-Module -Name xSystemSecurity
Install-Module -Name xDSCDomainJoin
Install-Module -Name xNetworking
Install-Module -Name xStorage
Install-Module -Name cAzureStorage
Install-Module -Name xSQLServer
Install-Module -Name xPendingReboot
Install-Module -Name xWindowsUpdate
Install-Module -Name SharePointDSC
Install-Module -Name xWebAdministration

Md infrastructure
Cd infrastructure

$repositoryZipUrl = "https://github.com/shurick81/SPConfStructor/archive/master.zip"
$zipFile = "$($env:TEMP)\spconfstructor.zip"
$currentPath = (Get-Item -Path ".\" -Verbose).FullName
Invoke-RestMethod -Uri $repositoryZipUrl -OutFile $zipFile
[System.Reflection.Assembly]::LoadWithPartialName( 'System.IO.Compression.FileSystem' ) | Out-Null
[System.IO.Compression.ZipFile]::ExtractToDirectory( $zipFile, "$currentPath" )

Cd SPConfStructor-master\SharePointOnPrem

.\azureDeploy.ps1
```

Depending on your current settings you may need to run this command before azureDeploy:

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`

3. Authenticate in Azure:

![image](https://user-images.githubusercontent.com/11289124/31043555-edcfaf10-a5c6-11e7-878b-f74efdd57577.png)

# Result to expect
The process should look like this and takes about 4 hours:

![image](https://user-images.githubusercontent.com/11289124/30885378-b460cb22-a31b-11e7-8814-eb55ba3e7c2b.png)