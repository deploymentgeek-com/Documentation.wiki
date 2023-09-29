## Add Computer to Collection via TS

The following task sequence runs one Powershell script with two parameters and two variables in order to remove the computer from the desired collection.

TS Variables
- `SCCMUser` : An SCCM account with access to the SMS Provider and sufficient access to add/remove devices from Collections
- `SCCMPassword` : The password to the account

Powershell Parameters
- `SMSProvider` : The site server with SMS Provider role
- `CollectionName` : The desired target Collection Name

Powershell Script Link:
- [Add-DeviceToCollection-CMAS.ps1](https://github.com/deploymentgeek-com/Documentation/blob/main/files/Infrastructure/Add-DeviceToCollection-CMAS.ps1)

Task Sequence Link:
- [Add Device to Collection (AdminService).zip](https://github.com/deploymentgeek-com/Documentation/blob/main/files/Task%20Sequences/Add%20Device%20to%20Collection%20(AdminService).zip)

![image](https://github.com/deploymentgeek-com/Documentation/assets/18225219/901d5cdc-6724-4c80-b756-51f0944c30ef)

![image](https://github.com/deploymentgeek-com/Documentation/assets/18225219/cefad5a8-940a-4c1b-8b96-64b78f249167)



## Remove Computer from Collection via TS

The following task sequence runs one Powershell script with two parameters and two variables in order to remove the computer from the desired collection.

TS Variables
- `SCCMUser` : An SCCM account with access to the SMS Provider and sufficient access to add/remove devices from Collections
- `SCCMPassword` : The password to the account

Powershell Parameters
- `SMSProvider` : The site server with SMS Provider role
- `CollectionName` : The desired target Collection Name

Powershell Script Links:

- [Remove-DeviceFromCollection-CMAS.ps1](https://github.com/deploymentgeek-com/Documentation/blob/main/files/Infrastructure/Remove-DeviceFromCollection-CMAS.ps1)
- [Remove-DeviceFromCollectionStartsWith-CMAS.ps1](https://github.com/deploymentgeek-com/Documentation/blob/main/files/Infrastructure/Remove-DeviceFromCollectionStartsWith-CMAS.ps1)

Task Sequence Links:
- [Remove Device from Collection (AdminService).zip](https://github.com/deploymentgeek-com/Documentation/blob/main/files/Task%20Sequences/Remove%20Device%20from%20Collection%20(AdminService).zip)
- [Remove Device from Collection StartsWith (AdminService).zip](https://github.com/deploymentgeek-com/Documentation/blob/main/files/Task%20Sequences/Remove%20Device%20from%20Collection%20StartsWith%20(AdminService).zip)


![image](https://github.com/deploymentgeek-com/Documentation/assets/18225219/2188fc5e-b155-4b0e-8e77-fa5aca5301b5)

![image](https://github.com/deploymentgeek-com/Documentation/assets/18225219/2e39a212-a3be-45f3-b723-8012d18a0fc3)

