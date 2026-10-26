## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Group Policy Object (GPO). |  |
| **Context** | Key | System.String | Specifies if the preference item is configured in the computer or the user configuration of the GPO. | `Computer`, `User` |
| **Key** | Key | System.String | Specifies the registry key, e.g. `HKEY_LOCAL_MACHINE\SOFTWARE\Contoso`. Registry preferences support every hive. |  |
| **ValueName** | Key | System.String | Specifies the name of the registry value. |  |
| **Action** | Write | System.String | Specifies the action of the preference item on the clients. Defaults to `Update`. | `Create`, `Replace`, `Update`, `Delete` |
| **Type** | Write | System.String | Specifies the registry value type. Required when `Ensure` is `Present` and `Action` is not `Delete`. | `String`, `ExpandString`, `Binary`, `DWord`, `MultiString`, `QWord` |
| **Value** | Write | System.String[] | Specifies the registry value data. DWord and QWord values are decimal or hexadecimal (`0x` prefix), Binary values are hexadecimal bytes (e.g. `01 ff`), MultiString values are several strings. |  |
| **Disabled** | Write | System.Boolean | Specifies if the preference item is disabled (not applied on the clients). Defaults to `$false`. |  |
| **Ensure** | Write | System.String | Specifies if the preference item should be present or absent. Defaults to `Present`. | `Present`, `Absent` |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **Order** | Read | System.Int32 | Returns the processing order of the preference item. |  |
| **ItemCount** | Read | System.UInt32 | Returns the number of preference items that exist for the registry value. |  |

## Description

This resource is used to configure a Registry preference item (Group Policy
Preferences, *Windows Settings\Registry*) in a Group Policy Object (GPO)
(`Get-GPPrefRegistryValue`, `Set-GPPrefRegistryValue`,
`Remove-GPPrefRegistryValue`).

Unlike registry-based policy settings (see [GPRegistryValue](GPRegistryValue))
preference items can write to any registry key and are not removed from the
clients when the GPO no longer applies.

| Action | Result on the clients |
| --- | --- |
| `Create` | Creates the value if it does not exist. |
| `Replace` | Deletes and recreates the value. |
| `Update` | Creates the value or changes its data (default). |
| `Delete` | Deletes the value. |

`Set-GPPrefRegistryValue` always creates a *new* preference item and never
changes an existing one. When the item differs from the configuration, the
resource therefore removes all items of the registry value and creates one
new item. When more than one item exists for the same value, the resource
reports the value as not in the desired state and replaces them with a single
item.

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The GPO must exist, e.g. created with the resource [GPO](GPO).
- The account the LCM runs as must have the permission `GpoEdit` on the GPO.

## Known issues

- Only preference items of registry *values* are supported, items that only
  create a registry key are not.
- Item-level targeting and the options on the tab *Common* can not be
  configured with the GroupPolicy cmdlets. When the resource replaces an
  item, these options are lost. Use [GPOImport](GPOImport) for such items.
- The processing order of the item (`Order`) is only reported. A replaced item
  is added at the end of the list.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPPrefRegistryValue).

## Examples

### Example 1

This example shows how to configure Registry preference items in the computer
and in the user configuration of a GPO.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPPrefRegistryValue AgentServer {
            Name      = 'Client Settings'
            Context   = 'Computer'
            Key       = 'HKEY_LOCAL_MACHINE\SOFTWARE\Contoso\Agent'
            ValueName = 'Server'
            Action    = 'Update'
            Type      = 'String'
            Value     = 'agent.contoso.com'
        }

        GPPrefRegistryValue AgentPorts {
            Name      = 'Client Settings'
            Context   = 'Computer'
            Key       = 'HKEY_LOCAL_MACHINE\SOFTWARE\Contoso\Agent'
            ValueName = 'Ports'
            Action    = 'Replace'
            Type      = 'MultiString'
            Value     = '443', '8443'
        }

        GPPrefRegistryValue HomePage {
            Name      = 'Client Settings'
            Context   = 'User'
            Key       = 'HKEY_CURRENT_USER\SOFTWARE\Contoso\Portal'
            ValueName = 'StartPage'
            Type      = 'String'
            Value     = 'https://intranet.contoso.com'
        }
    }
}
```

### Example 2

This example shows how to delete a value on the clients with a preference item,
and how to remove a preference item from the GPO.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPPrefRegistryValue DeleteOldServer {
            Name      = 'Client Settings'
            Context   = 'Computer'
            Key       = 'HKEY_LOCAL_MACHINE\SOFTWARE\Contoso\Agent'
            ValueName = 'OldServer'
            Action    = 'Delete'
        }

        GPPrefRegistryValue RemoveItem {
            Name      = 'Client Settings'
            Context   = 'User'
            Key       = 'HKEY_CURRENT_USER\SOFTWARE\Contoso\Portal'
            ValueName = 'Theme'
            Ensure    = 'Absent'
        }
    }
}
```
