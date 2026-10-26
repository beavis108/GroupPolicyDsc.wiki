## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Group Policy Object (GPO). |  |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **Comment** | Write | System.String | Specifies the comment (description) of the GPO. |  |
| **Status** | Write | System.String | Specifies which parts of the GPO are enabled. | `AllSettingsEnabled`, `UserSettingsDisabled`, `ComputerSettingsDisabled`, `AllSettingsDisabled` |
| **WmiFilterName** | Write | System.String | Specifies the name of the WMI filter linked to the GPO. An empty string removes the WMI filter. |  |
| **StarterGpoName** | Write | System.String | Specifies the name of a Starter GPO the GPO is created from. Only used when the GPO is created. |  |
| **PreviousName** | Write | System.String | Specifies a previous display name of the GPO. When the GPO `Name` does not exist but a GPO with this name does, that GPO is renamed instead of creating a new one. |  |
| **KeepLinks** | Write | System.Boolean | Specifies if the links of the GPO are kept when the GPO is removed. Defaults to `$false`. |  |
| **Ensure** | Write | System.String | Specifies if the GPO should be present or absent. Defaults to `Present`. | `Present`, `Absent` |
| **Id** | Read | System.String | Returns the unique identifier (GUID) of the GPO. |  |
| **Owner** | Read | System.String | Returns the owner of the GPO. |  |
| **ComputerVersion** | Read | System.UInt32 | Returns the Active Directory version number of the computer configuration. |  |
| **UserVersion** | Read | System.UInt32 | Returns the Active Directory version number of the user configuration. |  |

## Description

This resource is used to create, rename, change or remove a Group Policy
Object (GPO) (`New-GPO`, `Rename-GPO`, `Remove-GPO`).

Besides the GPO itself the resource manages the comment, the GPO status
(which parts of the GPO are enabled) and the WMI filter linked to the GPO.
A new GPO can be created from a Starter GPO (`StarterGpoName`).

When the GPO `Name` does not exist but a GPO named `PreviousName` does, the
existing GPO is renamed instead of creating a new one. The GUID, the links,
the permissions and the settings of the GPO are kept.

The settings of the GPO are managed with the resources
[GPRegistryValue](GPRegistryValue), [GPPrefRegistryValue](GPPrefRegistryValue)
or [GPOImport](GPOImport). Links are managed with [GPLink](GPLink) and
permissions with [GPPermission](GPPermission).

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The account the LCM runs as must be allowed to create GPOs (member of
  *Group Policy Creator Owners* or delegated in GPMC). Use
  `PsDscRunAsCredential` when the computer account has no permission.
- The WMI filter given in `WmiFilterName` must exist in the domain.

## Known issues

- Removing a GPO (`Ensure = 'Absent'`) also removes all links to the GPO in
  the domain unless `KeepLinks` is `$true`.
- `StarterGpoName` is only used when the GPO is created. Changing it later
  has no effect.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPO).

## Examples

### Example 1

This example shows how to create a GPO with a comment that only contains
computer settings (the user configuration is disabled).

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPO ServerBaseline {
            Name    = 'Server Baseline'
            Domain  = 'contoso.com'
            Comment = 'Security baseline for all member servers. Managed by DSC.'
            Status  = 'UserSettingsDisabled'
        }
    }
}
```

### Example 2

This example shows how to create a Starter GPO and a GPO that is created from
the Starter GPO and filtered with an existing WMI filter.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPStarterGPO ClientTemplate {
            Name    = 'Client Template'
            Comment = 'Template for client GPOs.'
        }

        GPO ClientSettings {
            Name           = 'Client Settings'
            StarterGpoName = 'Client Template'
            WmiFilterName  = 'Windows 11'
            DependsOn      = '[GPStarterGPO]ClientTemplate'
        }
    }
}
```

### Example 3

This example shows how to rename the GPO 'Old Server Policy' to 'Server
Baseline'. The GUID, links, permissions and settings of the GPO are kept. When
neither GPO exists, 'Server Baseline' is created.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPO ServerBaseline {
            Name         = 'Server Baseline'
            PreviousName = 'Old Server Policy'
        }
    }
}
```

### Example 4

This example shows how to remove a GPO and all its links.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPO LegacyPolicy {
            Name   = 'Legacy Policy'
            Ensure = 'Absent'
        }
    }
}
```
