## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Starter GPO. |  |
| **Comment** | Write | System.String | Specifies the comment of the Starter GPO. Only used when the Starter GPO is created. |  |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **Id** | Read | System.String | Returns the unique identifier (GUID) of the Starter GPO. |  |

## Description

This resource is used to create a Starter GPO (`Get-GPStarterGPO`,
`New-GPStarterGPO`). A Starter GPO is a template of Administrative Template
settings that new GPOs can be created from (see the property
`StarterGpoName` of the resource [GPO](GPO)).

The GroupPolicy module has no cmdlet to change or remove a Starter GPO or to
configure its settings. The resource therefore only makes sure the Starter
GPO exists. Its settings are edited in the Group Policy Management Editor.

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The Starter GPOs folder must exist in SYSVOL. Create it once in GPMC
  (*Starter GPOs* > *Create Starter GPOs Folder*).

## Known issues

- `Comment` is only used when the Starter GPO is created.
- Starter GPOs can not be removed with DSC. Remove them in GPMC.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPStarterGPO).

## Examples

### Example 1

This example shows how to create a Starter GPO.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPStarterGPO ServerTemplate {
            Name    = 'Server Template'
            Comment = 'Template for all server GPOs.'
        }
    }
}
```
