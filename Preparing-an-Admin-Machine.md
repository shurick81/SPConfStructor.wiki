In order to use SPConfiStructurer you need to make sure you have all the necessary PowerShell modules installed.
# AzureRM Module
## Check the current version of module
To find out your currently installed version run following PowerShell command:

`Get-Module -List AzureRM*`

SPConfiStructurer is compatible with AzureRm.Compute version 3.3.1.

![image](https://user-images.githubusercontent.com/11289124/30335910-37d11d58-97ec-11e7-9f66-39bd1f32c36a.png)

## Updating AzureRm module version
Run following commands:

```
Get-Module "azurerm*" -List | Uninstall-Module
Install-Module -Name AzureRM -Force
```

This might take more than ten minutes.