You can use these tested configurations in your projects.

## Basic installation

```
    Machines = @(
        @{
            Name = "SP2016dev01ad01"
            Roles = "AD"
            Memory = 1.5
            DiskSize = 30
            WinVersion = "2016"
            Image = "Win2016AD"
        }
        @{
            Name = "SP2016dev01sp01"
            Roles = "SQL", "SharePoint", "SingleServerFarm", "Code", "Configuration"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SQL2016SP2016CU201709EnRuSwNoCodeConf"
        }
    )
```

## Full production farm

```
    Machines = @(
        @{
            Name = "SP16infrdev1ad1"
            Roles = "AD"
            Memory = 1.5
            DiskSize = 30
            WinVersion = "2016"
            Image = "Win2016AD"
        }
        @{
            Name = "SP16infrdev1sq1"
            Roles = "SQL"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SQL2016"
        }
        @{
            Name = "SP16infrdev1sp1"
            Roles = "SharePoint", "WFE", "DistributedCache"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1sp2"
            Roles = "SharePoint", "SearchQuery"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1sp3"
            Roles = "SharePoint", "Application", "SearchCrawl"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1cl1"
            Roles = "Configuration"
            Memory = 1.5
            DiskSize = 30
            WinVersion = "10"
            Image = "Win10Conf"
        }
    )
```

## Full production farm with high availability

```
    Machines = @(
        @{
            Name = "SP16infrdev1ad1"
            Roles = "AD"
            Memory = 1.5
            DiskSize = 30
            WinVersion = "2016"
            Image = "Win2016AD"
        }
        @{
            Name = "SP16infrdev1sq1"
            Roles = "SQL"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SQL2016"
        }
        @{
            Name = "SP16infrdev1sp1"
            Roles = "SharePoint", "WFE", "DistributedCache"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1sp2"
            Roles = "SharePoint", "SearchQuery"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1sp3"
            Roles = "SharePoint", "Application", "SearchCrawl"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1sp4"
            Roles = "SharePoint", "WFE", "DistributedCache"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1sp5"
            Roles = "SharePoint", "SearchQuery"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1sp6"
            Roles = "SharePoint", "Application", "SearchCrawl"
            Memory = 14
            DiskSize = 120
            WinVersion = "2016"
            Image = "Win2016SP2016CU201709EnRuSwNo"
        }
        @{
            Name = "SP16infrdev1cl1"
            Roles = "Configuration"
            Memory = 1.5
            DiskSize = 30
            WinVersion = "10"
            Image = "Win10Conf"
        }
    )
```

