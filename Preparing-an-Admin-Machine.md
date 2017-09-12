In order to use SPConfiStructurer you need to make sure you have all the necessary PowerShell modules installed.
# AzureRM Module
## Check the current version of module
To find out your currently installed version run following PowerShell command:

`Get-Module -List AzureRM*`

SPConfiStructurer is compatible with AzureRm.Compute version 3.3.1.
## Updating AzureRm module version
Run following commands:

`get-module "azurerm*" -list | Uninstall-Module`
`Install-Module -Name AzureRM`

This might take more than ten minutes.