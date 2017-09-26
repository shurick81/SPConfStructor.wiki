Before using Azure virtual machine images you have to specify the existing storage account where images will be stored.
In azure parameters file specify following parameters:
```
    ImageResourceGroupName = "development"
    ImageStorageAccount = "development1234"
```

If the storage account does not exist you need to create it before running the deployment.

In main parameters file specify the name of the image in the machine parameters. For example:

```
        @{
            Name = "SP2016dev01sp01"
            Roles = "SQL", "SharePoint", "SingleServerFarm", "Code", "Configuration"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SQL2016SP2016CU201709EnRuSwNoCodeConfigurationV001"
        }
```
