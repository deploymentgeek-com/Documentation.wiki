![image](https://user-images.githubusercontent.com/18225219/153313985-c81e5be6-3306-410f-9299-bc780cff371b.png)

# Overview

The management and maintenance of updates in the MEMCM environment can be a daunting task.  This documentation aims at offering some solutions for managing the update processes from start to finish.

# Management Techniques

Here I have outlined the steps necessary for management at each level during ADR creation, deployment configurations, and potential customizations.

### ADR Creation
Automatic Deployment Rules (ADRs) can be utilized to automate much of the deployment processes needed during the maintenance cycles (usually monthly intervals).  

Review the following documentation on the options that are available to you for ADR configurations via the console or PowerShell.

> :blue_book: Microsoft Docs: [The Complete Guide to WSUS and Configuration Manager SUP Maintenance | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/sum/deploy-use/automatically-deploy-software-updates)  
> :blue_book: Microsoft Docs: [New-CMSoftwareUpdateAutoDeploymentRule - Configuration Manager PowerShell CMDLets | Microsoft Docs](https://docs.microsoft.com/en-us/powershell/module/configurationmanager/new-cmsoftwareupdateautodeploymentrule)  

Besides the options that are available in the console, the deployments that are created by the ADRs can be customized further via scripting (described below here).

## Manual Setup (Create ADR Wizard)
The default method of creating ADRs and running them offers a fair amount of flexibility with deployments.  In some situations it will work out of the box for admins and the goals of their respective teams.

See the following steps for creating an ADR via the Wizard:

#### Create Automatic Deployment Rule Wizard

> :boom: Launch the Create Automatic Deployment Rule Wizard in the console under the `Software Library > Software Updates > Automatic Deployment Rules` node  

#### General

Specify information about this ADR:  
>:small_blue_diamond: Name - Include only the ADR purpose here, no dates or times.  Date and time is appended to the SUG that is created by this ADR.  
>:small_blue_diamond: Description - Any pertinent information about this ADR purpose.  I recommend describing the updates group here.  This will usually have to do with Server or Workstation groupings.  
>:small_blue_diamond: Collection - The initial collection to target for deployment (you can add more deployments later)  
>:small_blue_diamond: Software Update Group - Create a new one each time  

Fill in the information and click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-001.png)

#### Deployment Settings

Specify Deployment Settings for the initial targeted collection: 
>:small_blue_diamond: Type of deployment - If you ever want a deadline date where updates get installed automatically, select `Required`  
>:small_blue_diamond: License Agreement - Approve License Agreements  

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-002.png)

#### Software Updates

This section allows you to select property filters for updates to be included in the package and Software Udpate Group.

>:small_blue_diamond: Product - Select all the desired products you want to include in this Software Update Group  
>:small_blue_diamond: Required - Configure a single rule with `>=1` meaning that at least one client detects that it requires the update for it to be included  
>:small_blue_diamond: Superseded - Set to `No`  

> :boom: You can test the filter by clicking `Preview` to see what shows up.  Keep in mind this is what it would pull in at the time you click the button, but at least this will give you an idea of what things will be included.  

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-003.png)

#### Evaluation Schedule

This section allows you to specify the intervals this ADR runs at.

Select `Run the rule on a schedule` and click `Customize`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-004.png)

> Select `Monthly` recurrence  
> Select Recur every `1` monhts on:  
> Select `First` and `Friday`  
> Click `OK` to continue  

> :boom: This configuration allows you to pull in mature updates, as the first Friday will always be prior to the second Tuesday.  If your company requires you to pull in updates early, you can set this to 1 day after the Second Tuesday.  

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-005.png)

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-006.png)

When completed click `Next`

#### Deployment Schedule

This section allows you to configure the timeframe for the initial targeted collection.

>:small_blue_diamond: Schedule evaluation - Time based on `Client local time`  
>:small_blue_diamond: Software available time - `Specific time:` - `3` `Days`  
>:small_blue_diamond: Installation deadline - `Specific time` - `10` `Days`  

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-007.png)

#### User Experience

This section allows you to configure the deployment user experience for the initial targeted collection.

>:small_blue_diamond: User notifications - `Display in Software Center, and only show notifications for computer restarts`  
>:small_blue_diamond: Deadline behavior - Check both `Software Update Installation` and `System restart (if necessary)` for maintenance window exemptions  
>:small_blue_diamond: Device restart behavior - Check `Servers` for suppression  
>:small_blue_diamond: Software Updates deployment re-evaluation behavior upon restart - Check `If any update in this deployment requires a system restart, run updates deployment evaluation cycle after restart`  

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-008.png)

#### Alerts

Here you set the alerts configuration for both the ADR schedule and the deployment for the initial targeted collection.

> :boom: Note the first line here is for setting the ADR alert, whereas the following settings are for the deployment for the initial targeted collection.  

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-009.png)

#### Deployment Package

This section allows you to configure the deployment package settings for this ADR run.

>:small_blue_diamond: Select `Create a new deployment package`  
>:small_blue_diamond: Name - Include the interval and scope of the updates included.  Something like `Monthly Server Updates`  
>:small_blue_diamond: Package Source - The full UNC path where you want to initially download the source content to prior to syncing to DPs  
>:small_blue_diamond: Check `Enable binary differential replication`  

> :boom: Note that when selecting `Create a new deployment package`, a new deployment package is created every time this ADR runs (just as a new Software Update Group is created) along with an appended date and time in the name.

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-010.png)

#### Distribution Points

This section allows you to choose which DPs, DP Groups, or Collections of either to distribute the update content to after the ADR completes.

> Select `Add` 
> Add any combination as needed  

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-011.png)

#### Download Location

This section allows you to choose where to download your updates from.  In most cases this will be directly from Microsoft.

Select `Download software updates from the Internet` and click `Next` to coninue

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-012.png)

#### Language Selection

Based on your settings in WSUS and the SUP configuration in MEMCM, you will select the languages you need for your environment.  You can further filter if necessary here.

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-013.png)

#### Download Settings

This section allows you to configure the client download settings for the deployment to the initial targeted collection.

>:small_blue_diamond: Deployment options - Select `Download software updates from distribution point and install`   
>:small_blue_diamond: Deployment options - Select `Download and install software updates from the distribution points in site default boundary group`  
>:small_blue_diamond: Check `If software updates are not available on distribution point in current, neighbor or site boundary groups, download content from Microsoft Updates.`  
>:small_blue_diamond: Check `Allow clients on a metered Internet connection to download content after the installation deadline, which might incur additional costs`  

When completed click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-014.png)


#### Summary

You will now see a summary of all the settings you configured for the ADR, the package creation, and the deployment for the initial targeted collection.  

If everything checks out, click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-015.png)

#### Completion

The creation now runs, and after success you will see the following details (basically more summary).

To finish click `Close`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-016.png)

#### Adding Further Deployments

As mentioned previously, you are able to add more deployments after the ADR is initially created.  To do so, right click the ADR, and select `Add Deployment`.  You can then go through the deployment settings for further deployments against this ADR.

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-ADRWizard-017.png)

### Deployment Phase Configurations

Consider phasing out your Software Update deployments with staggered deployment groups.  This allows you to easily configure different groups with phased availability and deadline dates.  There are a couple ways of configuring the phased approach.

For these examples I will use four phases.  You can configure as many phases as you need, named appropriately for your environment.

>:small_blue_diamond: Test  
>:small_blue_diamond: Pilot 1  
>:small_blue_diamond: Pilot 2  
>:small_blue_diamond: Prod  

#### Consecutive Grouping Approach

In this phased approach, each phase targets a collection of endpoints which are unique and distinct from each other.  The goal is to have each of the groups targeted at different times, and to be able to track the progress for each group separately.

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Update-Phases-001.png)

#### Ring Approach

In this phased approach, each phase targets a collection of endpoints which includes unique members and also includes the previously targeted collections.  This approach is less delineated, but simpler in terms of managing total numbers for compliance reporting.

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/UpdateRings-002.png)

## :sparkles: A Better Way

While utilizing the built-in method of ADRs is a huge time saver, there are still some missing pieces that some admins may want to implement.  The ADRs offer the ability to configure different deployments, but the availability and deadline dates and times are tied to the run time of the ADR (see [Deployment Schedule](#deployment-schedule)).  The default options can work fine if maintenance windows are utilized and the ADR runs without failure.  In scenarios where more honed timing is desired, and potentially without maintenance windows, the deployments will need to have a specific start time for both availability and deadlines.  

Consider the constraints of your environment when choosing how these deployments are configured.

### Scripting ADR Customizations

If the needs of your environment include a more specific start time for the availability and/or deadline, consider implementing a scripted solution.  One potential method looks like this:

1. Configure the ADR to deploy initially to a dummy collection with no members
2. After the ADR runs, run the script to modify the deployments for the generated SUG
3. Create new deployments according to your requirements
4. Delete the dummy deployment

Please see the following documentation on the MEMCM PowerShell CMDLets that can be utilized in automating this process further:

> :blue_book: Microsoft Docs: [New-CMSoftwareUpdateDeployment - System Center Configuration Manager PowerShell | Microsoft Docs](https://docs.microsoft.com/en-us/powershell/module/configurationmanager/new-cmsoftwareupdatedeployment) 

An example command to configure a deployment for an existing SUG:

``` PowerShell
New-CMSoftwareUpdateDeployment -SoftwareUpdateGroupName "MyNewSUG" -DeploymentName "YYYY-MM-Updates-MySUGName-MyCollectionName" -DeploymentType $DeploymentType -AcceptEula -AllowRestart:$True -RestartServer:$False -RestartWorkstation:$True -SoftwareInstallation "" -SendWakeupPacket:$True -TimeBasedOn LocalTime -UseBranchCache:$True -UserNotification DisplaySoftwareCenterOnly -VerbosityLevel OnlySuccessAndErrorMessages -AvailableDateTime "YYYY-MM-DD hh:mm:ss" -DeadlineDateTime "YYYY-MM-DD hh:mm:ss" -CollectionName "MyCollectionName" -DownloadFromMicrosoftUpdate:$False -GenerateOperationsManagerAlert:$False -GenerateSuccessAlert:$False -RequirePostRebootFullScan:$True -Confirm:$False
```

# Maintenance Windows

The proper configuration of maintenance windows is necessary to have the appropriate effect with your software updates.  There are various caveats involved in maintenance window behaviors so it is important to understand how they work before planning how to use them (or not).

Review the following documentation on maintenance windows in MEMCM.

> :blue_book: Microsoft Docs: [How to use maintenance windows in Configuration Manager - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/core/clients/manage/collections/use-maintenance-windows)  

# Software Update Point Configurations

The configuration of your Software Update Point (SUP) roles in your environment will affect the overall behavior of your update deployments.

Please review the following configuration options for the SUP role and configure as necessary.

## Synchronizations

Ensure the SUP is synchronizing successfully at your accepted interval.  It should synchronize and have the metadata for the updates you are wanting to pull in prior to running the ADRs.

Please review the following configuration options for the SUP synchronization and configure as necessary.

> :blue_book: Microsoft Docs: [Synchronize Software Updates - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/sum/get-started/synchronize-software-updates)  

## Products

Choose only products you need in your environment.  Also, consider one of the customized WSUS maintenance solutions to further filter out what shows up in the SCCM metadata.

> :blue_book: Microsoft Docs: [Configure Classifications and Products to Synchronize - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/sum/get-started/configure-classifications-and-products)  

# Software Update Groups

Software Update Groups are groupings of updates which are used to configure deployments against.  They can be created manually or automated with ADRs.

Review the following documentation on Software Update Groups.

> :blue_book: Microsoft Docs: [Example Scenario to Deploy and Monitor Monthly Software Updates - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/sum/deploy-use/example-scenario-deploy-monitor-monthly-security-updates)  

# WSUS Maintenance

WSUS is the backbone of the SUP role in MEMCM and it's health directly affects the efficiency of the updating environment.  It is best practice to implement at least the default maintenance items that are now available within MEMCM.

Review the following documentation on all the options that are available to you for WSUS maintenance in the console along with some preliminary maintenance items.

> :blue_book: Microsoft Docs: [Software Updates Maintenance | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/sum/deploy-use/software-updates-maintenance)  
> :blue_book: Microsoft Docs: [The Complete Guide to WSUS and Configuration Manager SUP Maintenance | Microsoft Docs](https://docs.microsoft.com/en-us/troubleshoot/mem/configmgr/wsus-maintenance-guide)  

Aside from the default console options and preliminary steps, there are further methods for thinning out the WSUS metadata and increasing its efficiency.  One fully-featured solution is built out by an MVP named Bryan Dam.  This solution utilizes some scripts which connect to WSUS directly and decline updates based on all sorts of logic.

> :blue_book: Resource Docs: [Latest Software Maintenance Script | DGA](https://damgoodadmin.com/2018/10/17/latest-software-maintenance-script-making-wsus-suck-slightly-less/)  

The tuning of WSUS is a key step to maintaining the overall performance of updates at every level.
