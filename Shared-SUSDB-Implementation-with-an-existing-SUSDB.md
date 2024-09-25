# Summary

The recommended posture for Software Update Point architecture is to house one SUP instance per 25k clients, on a shared SUSDB SQL database.  This allows for the removal of the need to sync downstream versions of the SUSDB database, so when the SUP sync is triggered, the metadata backend is updated for all SUP instances.  This requires some changes to how WSUS is configured on each SUP.

## Requirements
All of the WSUS servers (SUPs) that are to share SUSDBs should be running the following:
1. The same version of WSUS
2. The same WSUS updates installed
3. The same version of Windows
4. The same Windows updates installed

## Documentation

[TechCommunity - How to implement a shared SUSDB for Configuration Manager Software Update Points](https://techcommunity.microsoft.com/t5/configuration-manager-archive/how-to-implement-a-shared-susdb-for-configuration-manager/ba-p/274103)

[TechCommunity - How to Setup Network Load Balancing for Configuration Manager Software Update Points](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/how-to-setup-network-load-balancing-for-configuration-manager/ba-p/884816)

[MSDocs - NLB/Shared SUSDB Documentation](https://learn.microsoft.com/en-us/archive/blogs/wsus/configuring-wsus-6-x-for-network-load-balancing-nlb)

[MSDocs - Use a shared WSUS database for software update points](https://learn.microsoft.com/en-us/mem/configmgr/sum/plan-design/software-updates-best-practices#bkmk_shared-susdb)

[MSDocs - Create a Shared File Location for WSUS](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd939896(v=ws.10)?redirectedfrom=MSDN#create-a-shared-file-location)

[MSDocs - WSUS configurations](https://learn.microsoft.com/en-us/mem/configmgr/core/plan-design/configs/recommended-hardware?redirectedfrom=MSDN#bkmk_note2)

[MSDocs - WSUS Best Practices](https://learn.microsoft.com/en-us/troubleshoot/mem/configmgr/update-management/windows-server-update-services-best-practices)

[DevBlogs - Installing WSUS on Windows Server 2012](https://devblogs.microsoft.com/scripting/installing-wsus-on-windows-server-2012/)

## Prepare Primary SUP

- [ ]  Create WSUS Shared ContentPath
    - Give all SUP/WSUS servers Create permission on this share
    > ⚠️ Can be same location with existing data if desired


- [ ] Run WSUSUtil to change to the UNC ContentPath
    - Copy to new UNC path: 
    ```Powershell
    .\wsusutil.exe  movecontent <YOURNEWUNCPATH> <LOGFILE>
    ```

    > ⚠️ Just the UNC of the share, do not include the Content subdirectory here

    - _or_ in the event your share is the current content location with existing data: 
    ```Powershell
    .\wsusutil.exe  movecontent <YOURNEWUNCPATH> <LOGFILE> -skipcopy
    ```

- [ ] Check IIS, Registry, and SUSDB for changes made:
    - IIS:
        - Navigate to ```WSUS Administration > Content```
        - Right-Click the Content vDir and select ```Manage Virtual Directory```, then ```Advanced Settings```
        - Under ```Physical Path```, you may (or may not) notice that the path looks a little off. If you do not see ```\\``` in front of your server name, add it then click "Ok".
        - Check (and change) Content vDir Authentication Method:
            - Double-Click the Content vDir
            - Right-Click Anonymous Authentication > Edit
            - Select Application Pool Identity > OK
            - Restart IIS
    - Registry:
        - Navigate to ```HKLM\Software\Microsoft\Update Services\Server\Setup```
            - ContentDir: This will be the UNC path given (minus the WSUSContent subfolder)
            - PortNumber: The default port is 8530 or 8531 for SSL
            - SQLDatabaseName: This is always "SUSDB". It is not supported to rename the database
            - SQLServerName: This is the ServerName (and \Instance, if applicable)
            - UsingSSL: Set to 0 for false and 1 for true
    > ⚠️ Note that the registry will not show the WSUSContent subfolder
    - SUSDB:
    ```SQL
    USE [SUSDB];
    SELECT 
	[LocalContentCacheLocation]
    FROM
	[tbConfigurationB]
    ;
    ```
- [ ] Increase the WsusPool Queue Length to 2000.
- [ ] Increase the WsusPool Private Memory limit by four times, or set it to 0 (unlimited).
- [ ] Set the WsusPool Idle Time-out to 0 (down from the default of 20)
- [ ] Set the WsusPool Ping Enabled to False (from default of True)
- [ ] Set the WsusPool Regular Time Interval to 0 (to prevent a recycle, and modified from the default of 1740)


## Prepare Secondary SUP

- [ ] Remove SUP from all Boundary Groups
- [ ] Remove SUP role from server, reboot
- [ ] Uninstall WSUS
    - Open a PowerShell session as Administrator and uninstall WSUS completely with the following command:
    ```Powershell
    Remove-WindowsFeature -Name UpdateServices,UpdateServices-DB,UpdateServices-RSAT,UpdateServices-API,UpdateServices-UI -IncludeManagementTools
    ```
    - Delete the registry key ```HKLM\SOFTWARE\Microsoft\Update Services```
    - Delete the WSUS file from ```%appdata%\Microsoft\MMC```
    - Delete the Folder ```%ProgramFiles%\Update Services``` along with all of its subfolders and files.
    - Reboot
- [ ] Install WSUS
    - Open a PowerShell session as Administrator and uninstall WSUS completely with the following command:
    ```Powershell
    Install-WindowsFeature -Name UpdateServices-Services,UpdateServices-DB -IncludeManagementTools
    ```
    - Run WSUS Post-Install:
    ```Powershell
    .\Wsusutil.exe postinstall SQL_INSTANCE_NAME="<SQLSERVERNAME\INSTANCENAME>" CONTENT_DIR="<YOURNEWUNCPATH>"
    ```
    - Verify your local WSUS settings as you did with the Primary SUP
    - Modify your WSUSPool settings as you did with the Primary SUP

