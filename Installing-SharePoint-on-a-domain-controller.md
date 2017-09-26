As things stand now, installing SharePoint on the same box with domain controller causes errors.
Particularly, creating user profile service application requires using CredSSP and we could not yet find a way to make it working on the domain controller. Later on this issue will be fixed. Meanwhile, put SharePoint and AD roles on different nodes. For example:

```
    Machines = @(
        @{
            Name = "SP2016dev01ad01"
            Roles = "AD"
            Memory = 1.5
            DiskSize = 30
            WinVersion = "2016"
            Image = ""
        }
        @{
            Name = "SP2016dev01sp01"
            Roles = "SQL", "SharePoint", "SingleServerFarm", "Code", "Configuration"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = ""
        }
    )
```