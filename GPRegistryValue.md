## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Group Policy Object (GPO). |  |
| **Key** | Key | System.String | Specifies the registry key, e.g. `HKLM\Software\Policies\Microsoft\Windows NT\DNSClient`. `HKLM` (`HKEY_LOCAL_MACHINE`) configures the computer configuration, `HKCU` (`HKEY_CURRENT_USER`) the user configuration of the GPO. |  |
| **ValueName** | Key | System.String | Specifies the name of the registry value. Use `(Default)` for the default value of the key. |  |
| **Type** | Write | System.String | Specifies the registry value type. Required when `Ensure` is `Present` and `PolicyState` is `Set`. | `String`, `ExpandString`, `Binary`, `DWord`, `MultiString`, `QWord` |
| **Value** | Write | System.String[] | Specifies the registry value data. DWord and QWord values are decimal or hexadecimal (`0x` prefix), Binary values are hexadecimal bytes (e.g. `01 ff`), MultiString values are several strings. |  |
| **PolicyState** | Write | System.String | Specifies if the policy sets the value on the clients (`Set`) or deletes it (`Delete`). Defaults to `Set`. | `Set`, `Delete` |
| **Ensure** | Write | System.String | Specifies if the setting should be present in the GPO or absent (not configured). Defaults to `Present`. | `Present`, `Absent` |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |

## Description

This resource is used to configure a registry-based policy setting
(Administrative Template setting) in a Group Policy Object (GPO)
(`Get-GPRegistryValue`, `Set-GPRegistryValue`, `Remove-GPRegistryValue`).

The hive of `Key` decides where the setting is stored: `HKLM` configures the
computer configuration, `HKCU` the user configuration of the GPO.

| Ensure | PolicyState | Result on the clients | Cmdlet |
| --- | --- | --- | --- |
| `Present` | `Set` | The value is set. | `Set-GPRegistryValue -Type -Value` |
| `Present` | `Delete` | The value is deleted. | `Set-GPRegistryValue -Disable` |
| `Absent` | - | The setting is not configured. | `Remove-GPRegistryValue` |

The value is always declared as a string array, so one property can carry
every registry value type. `DWord` and `QWord` values can be decimal or
hexadecimal (`0x` prefix), `Binary` values are hexadecimal bytes (`01 ff`,
`01,ff` or `01ff`) and `MultiString` values are several strings. Values are
compared by their data, not by their spelling, so `0x10` and `16` are equal.

To find the registry key and value of an Administrative Template setting,
use the *Group Policy Settings Reference* spreadsheet or the ADMX file of the
setting.

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The GPO must exist, e.g. created with the resource [GPO](GPO).
- The account the LCM runs as must have the permission `GpoEdit` on the GPO.

## Known issues

- Every change of a setting increases the version of the GPO and makes the
  clients process the GPO again. The resource only changes a setting when it
  differs from the configuration.
- Settings that are not stored in the registry (security settings, scripts,
  software installation) can not be configured with this resource. Use the
  resource [GPOImport](GPOImport) for them.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPRegistryValue).

## Examples

### Example 1

This example shows how to configure registry-based policy settings of different
types in the computer and in the user configuration of a GPO.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        # Computer Configuration > Administrative Templates > Windows Components > AutoPlay Policies > Turn off Autoplay
        GPRegistryValue NoDriveTypeAutoRun {
            Name      = 'Server Baseline'
            Key       = 'HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer'
            ValueName = 'NoDriveTypeAutoRun'
            Type      = 'DWord'
            Value     = '0xFF'
        }

        # Computer Configuration > Administrative Templates > Network > DNS Client > DNS Suffix Search List
        GPRegistryValue DnsSearchList {
            Name      = 'Server Baseline'
            Key       = 'HKLM\Software\Policies\Microsoft\Windows NT\DNSClient'
            ValueName = 'SearchList'
            Type      = 'String'
            Value     = 'contoso.com,corp.contoso.com'
        }

        # User Configuration > Administrative Templates > Control Panel > Personalization > Screen saver timeout
        GPRegistryValue ScreenSaveTimeOut {
            Name      = 'Server Baseline'
            Key       = 'HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop'
            ValueName = 'ScreenSaveTimeOut'
            Type      = 'String'
            Value     = '900'
        }
    }
}
```

### Example 2

This example shows the difference between a setting that deletes a value on the
clients (PolicyState 'Delete') and a setting that is removed from the GPO
(Ensure 'Absent', not configured).

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPRegistryValue DeleteLegacyValue {
            Name        = 'Server Baseline'
            Key         = 'HKLM\Software\Policies\Contoso\Agent'
            ValueName   = 'LegacyServer'
            PolicyState = 'Delete'
        }

        GPRegistryValue NotConfigured {
            Name      = 'Server Baseline'
            Key       = 'HKLM\Software\Policies\Contoso\Agent'
            ValueName = 'DebugLevel'
            Ensure    = 'Absent'
        }
    }
}
```
