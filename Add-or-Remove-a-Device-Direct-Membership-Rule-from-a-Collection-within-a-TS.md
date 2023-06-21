## Add Computer to Collection via TS

The following task sequence runs one Powershell script with two parameters and two variables in order to remove the computer from the desired collection.

TS Variables
- `SCCMUser` : An SCCM account with access to the SMS Provider and sufficient access to add/remove devices from Collections
- `SCCMPassword` : The password to the account

Powershell Parameters
- `SMSProvider` : The site server with SMS Provider role
- `CollectionName` : The desired target Collection Name

Powershell Script Link:
https://github.com/deploymentgeek-com/Documentation/blob/main/files/Infrastructure/Add-ComputerToCollection.ps1

Task Sequence Link:
https://github.com/deploymentgeek-com/Documentation/blob/main/files/Task%20Sequences/Add-Computer-to-Collection.zip

## Remove Computer from Collection via TS

The following task sequence runs one Powershell script with two parameters and two variables in order to remove the computer from the desired collection.

TS Variables
- `SCCMUser` : An SCCM account with access to the SMS Provider and sufficient access to add/remove devices from Collections
- `SCCMPassword` : The password to the account

Powershell Parameters
- `SMSProvider` : The site server with SMS Provider role
- `CollectionName` : The desired target Collection Name

Powershell Script Link:
https://github.com/deploymentgeek-com/Documentation/blob/main/files/Infrastructure/Remove-ComputerFromCollection.ps1

Task Sequence Link:
https://github.com/deploymentgeek-com/Documentation/blob/main/files/Task%20Sequences/Remove-Computer-from-Collection.zip

