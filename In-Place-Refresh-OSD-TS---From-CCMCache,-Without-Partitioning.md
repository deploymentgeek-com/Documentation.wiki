# In-Place OSD Refresh

## Description
This documentation describes the method for creating a pair of Task Sequences in SCCM which perform the following:
- A Pre-Cache TS which caches all package content to the client prior to the OSD TS Deployment
  - This includes classic packages, driver packages, OS images, and Boot images
- Stores the package content in the CCMCache on volume D:
- The CCMCache should already be on volume D:
- The OSD TS runs without needing content from a DP from start to finish
- No physical disk partitioning is done in order to preserve secondary partition(s)
- The CCMCache is preserved at the end of the TS

## Pre-Cache TS
This task sequence is configured to simply download the content prior to the OSD TS running.  This allows the client to be staged well in advance, as well as accounting for any content changes as they are made.

![image](https://user-images.githubusercontent.com/18225219/236882381-659480f4-0a7d-4e72-bb9c-0dcfa9f37b8e.png)

Make sure to include all packages needed for the OSD TS, including:
- OS Image
- Boot Image
- Classic Packages
- Driver Packages
- SCCM Client Package
- Unattend Scripts (if needed)

### Pre-Cache TS Deployment
Deploy this task sequence as a required deployment to your target collection, with the following settings:

![image](https://user-images.githubusercontent.com/18225219/228030121-851e2f18-e46f-449a-8373-c609d3e13159.png)

It is important to note that in the event that this TS is not deployed, and the target devices are not pre-cached, they will download their content from the DP during the OSD TS (rather than erroring out).  It is possible to change that behavior if necessary.

## Collection Variable
Set the following collection variable to the Collection that this deployment will be advertised to.  

- `SMSTSLocalDataDrive` = `D:`

![image](https://user-images.githubusercontent.com/18225219/236880639-20566c1e-a4d5-4089-ba4f-312a9c7217f0.png)

This ensures the task sequence storage location is on the D: volume from start to finish.

## OSD TS
This task sequence is your ordinary OSD TS with a few modifications to manage the cache swapping throughout the various stages of deployment.

![image](https://user-images.githubusercontent.com/18225219/226374637-9071c36b-d0e6-4c77-9ecf-638e9a7b700c.png)

Set some initial variables:
- `OSDWipeDestinationPartition` = `True`
- `SMSTSPersistContent` = `True`
- `SMSTSPreserveContent` = `True`

![image](https://user-images.githubusercontent.com/18225219/226375134-d9039416-1f04-496d-9c24-d32b4dbb2f55.png)

You can reference the purpose of each TS Variable here:

https://learn.microsoft.com/en-us/mem/configmgr/osd/understand/task-sequence-variables

### The step `Move Packages to TS Cache`:
![image](https://user-images.githubusercontent.com/18225219/226377310-36a82ba8-861d-40b2-8d39-98b9a5a1a1d2.png)

This step is just another download content step, but note that this time it is downloading to the TS working directory.  This copies each listed package from the known cache (the CCMCache for the TS client in this scenario) to the TS working directory for immediate use whenever called later in the TS.  If any of the packages listed here are not in the CCMCache, they will be downloaded at this time.

### The step `Restart in Windows PE`:
![image](https://user-images.githubusercontent.com/18225219/226380614-9cad52a3-341a-450a-b106-f732106dc8aa.png)

This step simply reboots into the Windows PE wim associated with the TS.

### The step `Apply Operating System`:
![image](https://user-images.githubusercontent.com/18225219/226383462-b4b132ad-5db4-4708-b0ef-526461db9605.png)

This step applies the image from the local cache (still CCMCache at this point since that is the first place it checks).  Make sure the specify the volume drive letter for the OS here, rather than partition numbers.

### The next few steps will behave as usual:
- `Apply Windows Settings`
- `Apply Network Settings`
- `Apply Drivers`

### The step `Setup Windows and ConfigMgr`: 
![image](https://user-images.githubusercontent.com/18225219/226385626-6977bab6-b49e-46fc-9618-5f0b55b21a8c.png)

Note the added parameter:
`SMSCACHEDIR` = `D:\`

The location provided here is the root path for the `ccmcache` folder for the client that will be installed once in the Windows environment.  Do not include the `ccmcache` folder here, as that will be created under the path given.

### The next steps will be under a block where packages are installed according to your specifications.

### Following those steps will be the `Finalization` block as follows:

### The step `Clear CCMCache`:
![image](https://user-images.githubusercontent.com/18225219/226389631-3e183d3a-b0da-4452-b1dc-848c23e1c63a.png)

Run this `Powershell` code for this step:

```Powershell
## Forcibly Remove Cache Elements Iteratively
$UIResourceMgr = New-Object -ComObject UIResource.UIResourceMgr
$Cache = $UIResourceMgr.GetCacheInfo()
$CacheElements = $Cache.GetCacheElements()

ForEach ($Element in $CacheElements) {
    $Cache.DeleteCacheElementEx($Element.CacheElementID, $true)
}

## Clean up remaining folders
$RemainingFolders = (Get-ChildItem -Path $Cache.Location)
ForEach($Folder in $RemainingFolders){
    Remove-Item -Path $Folder.FullName -Recurse -Force -Confirm:$false
}
```

The reason this step is necessary is so that the new client setup with the same `ccmcache` location does not clobber the old `ccmcache` folder.  In the event this content was not cleared out, the new client `ccmacache` subfolders would hold duplicate content, creating inconsistencies for the new client going forward.  With a fresh folder to start with (and the following step to populate the appropriate content), the new client will be in a consistent state in terms of it's `ccmcache`.

### The step `Rebuild CCMCache`:
![image](https://user-images.githubusercontent.com/18225219/226390979-4e461ace-10c6-42a5-ae73-08de962ff7a9.png)

This is yet again just another download content task, but this time the content is downloaded from the TS cache to the `ccmcache` location.  This makes the process just a simple filesystem copy since there is already a local TS cache.

### And finally, the step `Restart Computer` completes the OSD task sequence.

