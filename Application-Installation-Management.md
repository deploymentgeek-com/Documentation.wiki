![image](https://user-images.githubusercontent.com/18225219/153313985-c81e5be6-3306-410f-9299-bc780cff371b.png)

# Overview
There are various methods to use for application deployments in MEMCM.  The following management framework can be used to account for most scenarios from small to very large-scale environments.

# Methodology
Software publishers will often distribute their applications via MSI or EXE installers with parameters and configuration options suited for Enterprise deployments, with a parameter which allows for silent installation.  In order to account for both of these installation types (including the various implementation styles for each), a script wrapper is often the best method for accounting for such diversity.  Utilizing a script wrapper framework usually saves time in the reproduction of apps in environments where application packaging is an on-going production.

The script wrapper method of Application Management in SCCM is designed to accommodate most scenarios.  In many cases, a copy of the old package along with an editing of the source location and version numbers is all that is needed to get a new package spun up.

# The Wrappers
There are various frameworks in the community which are offered as one-stop solutions.  They range from basic homebrew scripts that amount to a few lines of code, to full-fledged frameworks which include executables.  I will be focusing on two options, one for each side of this spectrum.  The first is a full-fledged framework called Powershell AppDeploy Toolkit (PSADT as it is widely known) which can assist in a wide range of app deployment methods, but is especially useful for workstation deployments where user interaction is desired. The second is a basic implementation of a custom wrapper which will accommodate most fully silent scenarios.

### Powershell AppDeploy Toolkit (PSADT)

> :blue_book: Resource Docs: <a href="https://psappdeploytoolkit.com" target="_blank">PSAppDeployToolkit</a>

<img src="https://user-images.githubusercontent.com/18225219/153314193-92155935-ebb0-4d3a-81bc-4c4421dfa88c.png" width="50" />

This framework is robust and open-source, with a large community of support.  It offers expanded log capturing, a popup notification framework, and detection logic scripts.  The whole gamut of customization exists here.  While this solution is absolutely fully-featured, it can also be overkill.

For detailed information on how to implement this solution, see the docs on their website (above).

### Custom Wrapper

Sometimes keeping it simple is better.  A method I have used for quite a while is to use a Powershell script as a wrapper for the install and uninstall commands, with the detection logic being based on file version or registry entry information.  

The following is an example of a custom installation script, with a command line example for invoking either an executable or an MSI installer:

> Install.ps1
``` PowerShell
# Install Script

# Executables
Start-Process -FilePath "C:\Path\To\Installer.exe" -Wait -ArgumentList "/Param1 /Param2 /Etc" 

# MSI
Start-Process MSIEXEC.EXE -Wait -ArgumentList "/i C:\Path\To\Installer.msi /qn /norestart"
```

The following is an example of a custom uninstallation script, with a command line example for invoking either an executable or an MSI uninstaller:
> Uninstall.ps1
``` PowerShell
# Uninstall Script

# Executables
Start-Process -FilePath "C:\Path\To\Program\Uninstaller.exe" -Wait -ArgumentList "/Param1 /Param2 /Etc" 

# MSI
Start-Process MSIEXEC.EXE -Wait -ArgumentList "/x C:\Path\To\Program\Uninstaller.msi /qn /norestart"
```


# Management Techniques
Here I have outlined the steps necessary for management at each level during application package creation, deployment, and upgrade (migration).

### Source Content Path Best Practices
When sharing out application content in a shared path (UNC), it is best practice to follow a structure that will be easily manageable with future sprawl in mind.  The following folder structure will prove to satisfy most environments well:

> :boom: Use `Share Name` > `Applications` > `Product Name` > `Architecture` > `Full Version Number`
> and for Vendors with multiple products in your environment, consider 
> `Share Name` > `Applications` > `Vendor Name` > `Product Name` > `Architecture` > `Full Version Number`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/MEMCM-Content-Source-Folders-001.png)

### Application Creation

Review the following documentation on detailed notes on all the options that are available to you in the application creation process.

> :blue_book: Microsoft Docs: [Create Applications - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/create-applications)

The remainder of this article will focus on the management process of an application using the custom wrapper method.  It can be replicated to be utilized for other wrapper scenarios with minor tweaking.

The initial creation and deployment of the application will follow this basic outline:

1. Create a new application using the [Create Application Wizard](#create-application-wizard) 
2. [Distribute Content](#distribute-content) to distribution points
3. [Deploy the application](#deployment) to endpoints

#### Create Application Wizard

> :boom: Launch the Create Application Wizard in the console under the `Software Library > Applications` node

Select `Manually specify the application information` and click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Create-Application-Wizard-001.png)

#### General Information

Specify information about this application:  
>:small_blue_diamond: Name - Include only the software name, no version or publisher information here  
>:small_blue_diamond: Publisher - Include the primary publisher only, no software categories  
>:small_blue_diamond: Software Version - Try to be as specific as possible, with revision number  
>:small_blue_diamond: Date Published - Today's date  

Fill in the information and click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Create-Application-Wizard-002.png)

#### Software Center

The Software Center section describes what information will show up in the Software Center.

Fill in this section and click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Create-Application-Wizard-003.png)

#### Create Deployment Type

Deployment types are somewhat of an enigma for those who are new to the MEMCM application model.  Think of them as various iterations of the same application with different configurations for different endpoint types.  For example, you can package x86 and x64 separately for the same application and offer two deployment types in the same application which have rules set for architecture.  There are various other scenarios where including more than one deployment type in an application make sense.  

It is basically my practice to keep applications and their deployments as simple as possible, and I have always kept 99% of all applications to a single deployment type.

Review the following documentation on detailed notes on all the options that are available to you in the Deployment Type creation process.

> :blue_book: Microsoft Docs: [Create Deployment Types for the Application - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/create-applications#bkmk_create-dt)

To add a new Deployment Type, click `Add`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Create-Application-Wizard-004.png)

Select `Manually specify the deployment type information` with Type `Script Installer` and click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-001.png)

Specify the name for the application Deployment Type here.  This does not show up anywhere outside of metadata.

Type in the name and click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-002.png)

The Content section is where the source content location will be specified.  Please consider this path carefully, as the entire folder will be synchronized as the package source for this application.  In scenarios where there are multiple versions and/or architectures for an application, make sure to create a folder structure to accommodate the different content sources for each.  See more information about the content source folder structure in [Source Content Path Best Practices](#source-content-path-best-practices).  

>:small_blue_diamond: Specify the Content location.  This must be a UNC path to a folder share.  
>:small_blue_diamond: Specify the Installation program.  When you click browse, the UNC path selected as the content source location will be opened for browsing.  In order to see all file types, make sure to change the dropdown filter from `*.exe` to `*.*`.  Select the installation script (the PowerShell script created in the package previously).  
>:small_blue_diamond: Specify the Uninstallation program.  In most cases you will want an uninstallation method, so duplicate what you performed for the installation program but select the uninstallation script here.  

After filling in the Source Content information click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-003.png)

Adding a detection method is the next step.  A detection method is the way the Deployment Type will determine whether the application is successfully installed after completing.  Most applications either exist as an executable on the system, or leave some metadata about the application in the registry somewhere.  My preference is always to check for the application executable existence (in the expected path) along with file version if that is an option.

To add a detection method click `Add Clause`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-004.png)

>:small_blue_diamond: Select the `File System` setting type  
>:small_blue_diamond: Specify `File` type  
>:small_blue_diamond: Select the full path to the executable file  
>:small_blue_diamond: Specify the file name  
>:small_blue_diamond: Select `The file system setting must satisfy the following rule to indicate the presence of this application`  
>:small_blue_diamond: Specify `Version` property  
>:small_blue_diamond: Specify `Greater than or equal to` operator  
>:small_blue_diamond: Specify the full version number of the executable (see file properties)  

After specifying all the detection rule logic click `OK`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-005.png)

You will see the detection rule in the clause section.

To continue click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-006.png)

The User Experience section describes how the application installation will behave in the userspace context on the endpoint.  If a user is logged in (either local console or RDP) then the user can potentially see installers that run in the SYSTEM context, so the configuration here is important when there is potential for modal prompts.  It is my practice to always control the behavior by hiding any modals by offering as many silent parameters to the installation script as well as hiding visibility here.

>:small_blue_diamond: Specify `Install for system` installation behavior  
>:small_blue_diamond: Specify `Whether or not a user is logged on` logon requirement  
>:small_blue_diamond: Specify `Hidden` installation program visibility  

To continue click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-007.png)

Requirements can be specified for the Deployment Type to further filter out endpoint types that will be used for this deployment type (as described previously).  In hybrid environments, specifying this would make sense.  It has been my practice to limit endpoint targets to the deployment collection and keep the application model as simple as possible, so I am skipping this.

To continue click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-008.png)

Software dependencies can be specified for the Deployment Type to require other applications (or rather, their Deployment Types) to be installed prior to this Deployment Type.  For simple applications, this is not required.

To continue click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-009.png)

You will be shown a summary of the Deployment Type settings you configured.

To continue click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-010.png)

Once the Deployment Type is created, you will see a successful completion message.

To finish click `Close`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-Settings-011.png)

Now you will see the Deployment Type created.

To continue click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Create-Application-Wizard-005.png)

#### Completion

At this point you will see a Summary of the Application.

To continue click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Create-Application-Wizard-006.png)

You will see the creation progress, and once that has completed you will see an application completion message.

To finish click `Close`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Create-Application-Wizard-007.png)

#### Post-Completion Configurations

After completing the creation of the application package, there are a couple remaining options that were not available in the wizard which I like to modify in the Deployment Type settings.

To modify these settings, open the package:

> :boom: Find the created application under the `Software Library > Applications` node, right click on it and select `Properties`


Select the `Deployment Types` tab, select the deployment type, and click `Edit`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-PostSettings-001.png)

Select the `Content` tab and specify `Download content from distribution point and run locally` deployment options

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-PostSettings-002.png)


**No Specific Action** is a behavior which does not look at the exit code for installation success.  The reason I select this option rather than use the exit code as an indicator is to simplify the check against the system to the post-installation detection method which in theory will show the correct result based on the existence of the executable on the system.  Please note that some application installation behaviors could be more complicated than this simple check and the use of exit codes could be necessary.  In my experience this is usually not the case.  But for the sake of clarity, make sure to test your application installation behaviors prior to implementing this setting!

Select the `User Experience` tab and specify `No specific action` for `Should Configuration Manager enforce specific behavior regardless of the application's intended behavior?`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DeploymentType-PostSettings-003.png)

Click `OK` to save the new Deployment Type settings, then `OK` on the application package to save all the new settings.

#### Distribute Content
The content distribution for your application is basically the action of copying the content source location files to your distribution points.  You will want to think about how you want to make the package available to your physical locations.  You should already have an infrastructure which makes content available to your sites by way of a distribution point either locally or semi-locally.  When deciding which distribution points or distribution point groups to distribute to, ensure you are targeting the correct endpoint locations.  Some applications are only made available regionally, and will only need to be available to certain locations as a result.  In many cases, all distribution points will need the package content.

> :boom: Find the created application under the `Software Library > Applications` node, right click on it and select `Distribute Content`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DistributeContent-001.png)

The General section shows the application package you selected for distribution

> :boom: Notice the `Detect associated content dependencies and add them to this distribution` selection.  This will also add packages this application depends on for distribution.

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DistributeContent-002.png)

The Content section shows all the application packages that will be distributed (including any other packages required by this application selected if selected previously)

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DistributeContent-003.png)

The Content Destination section is where we select all the Collections, Distribution Points, or Distribution Point Groups for distribution targeting.  

>:small_blue_diamond: Adding a collection here will distribute to distribution points associated with the collection(s) selected  
>:small_blue_diamond: Adding a distribution point here will add the specific distribution point to the list  
>:small_blue_diamond: Adding a distribution point group here will add the distribution point group name (which includes a specific list of distribution points)  

Select all the targets and click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DistributeContent-004.png)

You will now see all the targets selected for deployment.  Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DistributeContent-005.png)

A summary of the distribution is shown.  Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DistributeContent-006.png)

You will see the distribution queue creation progress, and once that has completed you will see a completion message.

To finish click `Close`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/DistributeContent-007.png)

### Deployment
The next action to take for applications is to deploy them to endpoints. There are two types of deployments: **`Available`** and **`Required`**.  An available deployment is basically just the act of making an application available in the Software Center as installable for a device or user (via Collections) by policy, whereas a required deployment is enforcing an installation at a specified deadline by policy.

Review the following documentation on detailed notes on all the options that are available to you in the application deployment process.

> :blue_book: Microsoft Docs: [Deploy Applications - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/deploy-applications)  
> :blue_book: Microsoft Docs: [Install App for Device - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/install-app-for-device)  

#### Available Deployment
The following procedures are used to configure an available application deployment:

> :boom: Find the created application under the `Software Library > Applications` node, right click on it and select `Deploy`

Click `Browse` to select the collection to target

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-001.png)

Select `Device Collections`, select the desired device collection and click `OK`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-002.png)

You will see the application and the target collection selected.  Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-003.png)

If the option to distribute was selected previously, the distribution options show up here.  See [Distribute Content](#distribute-content) for an explanation of the options here.

Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-004.png)

>:small_blue_diamond: Specify `Install` action  
>:small_blue_diamond: Specify `Available` purpose  

Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-005.png)

Specify the time you would like to make the deployment available in the Software Center

Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-006.png)

The default user experience is generally good here.
Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-007.png)

You can setup alerting if desired here.
Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-008.png)

A deployment settings summary is shown here.
Click `Next`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-009.png)

A successfully configured deployment will show details of the configration.
Click `Close`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Deploy-Apps-010.png)


#### Required Deployment

Configuring a required deployment is essentially the same as the available deployment, but one additional option is to set the deadline time for installing the application.  The available time is there still to make the application available at a certain time, along with the later time when it is installed automatically.

### Uninstall Deployment

Review the following documentation on detailed notes on all the options that are available to you in the application uninstallation process.

> :blue_book: Microsoft Docs: [Uninstall Applications - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/apps/deploy-use/uninstall-applications)  

Another option for application deployments is the `Uninstall` action.  When setting up the deployment, if application has an `Uninstall` method available to it, the `Uninstall` action will be made available.  If the `Uninstall` action is selected, the deployment will trigger an uninstall of the application.  One caveat for this deployment action is that if this application is targeted to a collection for the `Install` action, the `Uninstall` deployment will not be allowed to be created while that collection is still targeted for the `Install` action.  Make sure that existing deployments are removed for the collections targeted for uninstall first.   

### Upgrade
In most environments that have been around for longer than a few months, the need to manage application versions and upgrade methodology becomes apparent.  Most software publishers follow a consistent pattern of installer patterns, allowing for some degree of duplication from one application package to the next.  My preferred model of application upgrades is to copy an existing version of application package, and editing the following for the new version:

1. Test application update behavior locally
Most applications can be installed as an upgrade to previous versions of the same application.  Usually the installer will detect the previous version of an application and install the new version as a replacement of the old version.  In these cases, the application upgrade process is simplified to deleting deployments of the old application, and phasing in a deployment of the new application version.  In the case that the application installation behavior is such that the new application does not act as an upgrade, other measures are required for upgrade.  In this case it is my practice to utilize task sequences to first Uninstall the previous version, then Install the new version.

> :boom: Before pulling any application package into MEMCM, it is necessary to test the installation, uninstallation, and upgrade behaviors locally so that an understanding of the deployment requirements can inform you on the appropriate upgrade paths to be taken.  

> :blue_book: Microsoft Docs: [Delete App Deployments - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/MEM/configmgr/apps/deploy-use/disable-delete-deployments#delete)  
> :blue_book: Microsoft Docs: [Create a task sequence for non-OS deployments - Configuration Manager | Microsoft Docs](https://docs.microsoft.com/en-us/mem/configmgr/osd/deploy-use/create-a-task-sequence-for-non-operating-system-deployments)  

2. Copy the existing application package
Once an application is created with all the desired settings, the best way to create an application for a newer version of the application is to make a copy of the application in SCCM, then edit the new application to reflect the new application's differences.  This allows for a quick turn-around in application creation and testing time.

To make a copy of an application package, right-click on an application in the console and click `Copy`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Application-Copy-001.png)

The new application will show up in the node as `OldAppName-Copy`

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Application-Copy-002.png)

3. Modifty Package Name, Content Source location, Version information, and detection methods
Now that you have a copy of the old application package, you want to edit the objects in the new application to reflect the new package information.

>:small_blue_diamond: Modify the Package Name  
Each application in the MEMCM environment must have a unique name, so when renaming the application keep this in mind.  

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Application-Metadata-Modification-001.png)

I like to add the version number to the new application temporarily until this new version becomes fully deployed and is then rendered the current version.

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Application-Metadata-Modification-002.png)

>:small_blue_diamond: Modify the Version Information  

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Application-Metadata-Modification-003.png)


>:small_blue_diamond: Modify the Source Content Location  

Modify the source content location in the Deployment Type properties.  Select the Deployment Type, and click `Edit`

On the `Content` tab, change the path to the UNC location of the new application.

> :boom: Remember to adhere to the best practices concerning source content path management. See [Source Content Path Best Practices](#source-content-path-best-practices).  

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Application-Metadata-Modification-004.png)

>:small_blue_diamond: Modify the Detection Method  

On the `Detection Method` tab, select the Detection Method and click `Edit Clause`

Modify the Value of the version to reflect the new file version

> :boom: Some applications place new versions in different paths reflecting the application version.  In this case, make the appropriate change in the path as well.

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Application-Metadata-Modification-005.png)

4. Distribute Content
> :boom: Make sure you [Distribute Content](#distribute-content) of the new application to appropriate Distribution Points.

5. Test the upgrade method

At the point when you are ready to test a new application upgrade, you can test while the previous application version still has an active deployment if your detection method looks for a file version in the same installation path.  The check against a file version greater than or equal to the expected version will recognize that the previous version of the application is installed when a newer version of the expected file version is found.

> :boom: In cases where you have different paths or filenames to account for in the version change, past deployments will need to be disabled or deleted.

For basic application implementations that only require the installer to be run over the top of the old version, test the upgrade by deploying the new application as `Available` to your user account, login to a test workstation as that user, and install the new application from the Software Center.  Troubleshoot the installation success by checking the `Programs and Features` for the new version.

For more involved application upgrade implementations where an uninstallation is required, you will want to create a task sequence to first uninstall the previous version, then install the new version.

The upgrade application task sequence will look something like this:

![image](https://github.com/deploymentgeek-com/Documentation/blob/main/images/Upgrade-Application-TaskSequence-001.png)

> :boom: Currently, application uninstall actions are not available directly in task sequences.  In order to perform an application uninstall, use the `Run PowerShell Script` task, and paste the contents of the Uninstall.ps1 that is used for that application.  If the Uninstaller requires the installation package (an uncommon scenario), another method is required which includes creating a package with the Installation content for use in the task sequence.

If the application upgrade fails, see the following logs for potential failures:

>:small_blue_diamond: The installer log file located in C:\Windows\Temp (or elsewhere)  
>:small_blue_diamond: C:\Windows\CCM\Logs\smsts.log (for task sequence deployments only)  
>:small_blue_diamond: C:\Windows\CCM\Logs\AppEnforce.log  
>:small_blue_diamond: C:\Windows\CCM\Logs\AppDiscovery.log  
>:small_blue_diamond: C:\Windows\CCM\Logs\AppIntentEval.log  
>:small_blue_diamond: C:\Windows\CCM\Logs\CAS.log  
>:small_blue_diamond: C:\Windows\CCM\Logs\ContentTransferManager.log  
>:small_blue_diamond: C:\Windows\CCM\Logs\DataTransferService.log  

6. Schedule further deployments

After you have successfully validated the upgrade path via the available deployment, you can begin scheduling [required deployments](#required-deployment) on a schedule to collections which target devices in various ugprade rings.  It is usually beneficial to have the first couple rings consist of small groups of users that you can easily reach personally for feedback.

