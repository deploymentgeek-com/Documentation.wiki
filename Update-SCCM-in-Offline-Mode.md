## Use the Service Connection Tool

https://learn.microsoft.com/en-us/mem/configmgr/core/servers/manage/use-the-service-connection-tool

https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/updating-configuration-manager-in-offline-mode-with-the-service/ba-p/1410282

https://learn.microsoft.com/en-us/troubleshoot/mem/configmgr/setup-migrate-backup-recovery/understand-troubleshoot-updates-servicing

https://learn.microsoft.com/en-us/mem/configmgr/core/servers/manage/update-reset-tool


1. Run this on the Site Server:

```Powershell
ServiceConnectionTool.exe -Prepare -UsageDataDest .\Data\DataUsage.cab
```

2. Run this on an internet-enabled computer:

```Powershell
ServiceConnectionTool.exe -Connect -DownloadSiteVersion -UsageDataSrc .\Data -UpdatePackDest .\Packages
```

3. Run this on the Site Server:

```Powershell
ServiceConnectionTool.exe -Import -UpdatePackSrc .\Packages
```

> After a few minutes, the updates will appear in the SCCM console in "Ready to Download" Status

4. Restart the SCCM component named "SMS_DMP_DOWNLOADER"

> Be patient few minutes and the status will change to "Downloading"

Follow the activities in the log file named "dmpdownloader.log"

5. When the status is changed to "Ready to install" you are all set
