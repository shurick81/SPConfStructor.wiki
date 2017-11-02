# The shortest way to make SPConfStructor useful for your projects

1. Open your project folder in PowerShell console.
2. Run the script:

```
Md infrastructure
Cd infrastructure

$repositoryZipUrl = "https://github.com/shurick81/SPConfStructor/archive/master.zip"
$zipFile = "$($env:TEMP)\spconfstructor.zip"
$currentPath = (Get-Item -Path ".\" -Verbose).FullName
Invoke-RestMethod -Uri $repositoryZipUrl -OutFile $zipFile
[System.Reflection.Assembly]::LoadWithPartialName( 'System.IO.Compression.FileSystem' ) | Out-Null
[System.IO.Compression.ZipFile]::ExtractToDirectory( $zipFile, $currentPath )

Cd SPConfStructor-master\SharePointOnPrem
.\installAdminModules.ps1
.\azureDeploy.ps1
```

Depending on your current settings you may need to run this command before azureDeploy:

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`

3. Authenticate in Azure:

![image](https://user-images.githubusercontent.com/11289124/31043555-edcfaf10-a5c6-11e7-878b-f74efdd57577.png)

# Result to expect
The process should look like this and takes about 4 hours:

![image](https://user-images.githubusercontent.com/11289124/30885378-b460cb22-a31b-11e7-8814-eb55ba3e7c2b.png)

# Demo Video
[![SPConfStructor Demo Video](https://user-images.githubusercontent.com/11289124/31056455-87ad4cbe-a6da-11e7-8e81-8c87703b0a78.png)](https://www.youtube.com/watch?v=QX7Nw5kD7T8)

# Known Issues
1. You can receive following error:

`New-AzureRmStorageAccount : A task was canceled.`

In this case refer to [Updating AzureRm Module Version](Preparing-an-Admin-Machine#updating-azurerm-module-version).