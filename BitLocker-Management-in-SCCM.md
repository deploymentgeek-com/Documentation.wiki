## Group Policy Settings
https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/mbam-v25/hiding-the-default-bitlocker-drive-encryption-item-in-control-panel-mbam-25

## Hiding Shell Options
```Registry
[-HKEY_CLASSES_ROOT\Drive\shell\change-passphrase]
[-HKEY_CLASSES_ROOT\Drive\shell\change-pin]
[-HKEY_CLASSES_ROOT\Drive\shell\decrypt-bde]
[-HKEY_CLASSES_ROOT\Drive\shell\encrypt-bde]
[-HKEY_CLASSES_ROOT\Drive\shell\encrypt-bde-elev]
[-HKEY_CLASSES_ROOT\Drive\shell\manage-bde]
[-HKEY_CLASSES_ROOT\Drive\shell\manage-bde-elev]
[-HKEY_CLASSES_ROOT\Drive\shell\mbam-manage]
[-HKEY_CLASSES_ROOT\Drive\shell\resume-bde]
[-HKEY_CLASSES_ROOT\Drive\shell\resume-bde-elev]
[-HKEY_CLASSES_ROOT\Drive\shell\unlock-bde]
```

## Client Management Tools
https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-use-bitlocker-drive-encryption-tools-to-manage-bitlocker

## Clearing TPM via Powershell
https://learn.microsoft.com/en-us/powershell/module/trustedplatformmodule/clear-tpm

```Powershell
# Clear TPM
$OwnerAuth = (Get-TPM | Select-Object -ExpandProperty OwnerAuth)
Clear-Tpm -OwnerAuthorization $OwnerAuth
```

## Key Retrieval
The following websites will offer both helpdesk and user-based key retrieval mechanisms via web portals.  This is a re-use of the original MBAM tooling, but continues on in SCCM as a native user portal solution:

https://learn.microsoft.com/en-us/mem/configmgr/protect/deploy-use/bitlocker/setup-websites

