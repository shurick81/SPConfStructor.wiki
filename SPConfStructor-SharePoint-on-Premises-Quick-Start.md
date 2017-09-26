The shortest way to get familiar with SPConfStructor:

1. Make sure you have AzureRM.Compute PowerShell module 3.3.1 or higher on your machine. You can read here about how to do it: [[Preparing-an-Admin-Machine]].
2. Copy SharePointOnPrem folder on your machine.
3. In PowerShell, run `cd c:\github\projectfolder\Infrastructure\SharePointOnPrem`, but substitute the folder with your specific project folder.
3. Run "azureDeploy.ps1".
4. Authenticate.
5. Wait until the script finishes and connects you to the new machines via RDP.

The process should look like this and takes about 4 hours:

![image](https://user-images.githubusercontent.com/11289124/30885378-b460cb22-a31b-11e7-8814-eb55ba3e7c2b.png)