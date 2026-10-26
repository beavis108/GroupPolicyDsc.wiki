## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Group Policy Object (GPO). |  |
| **Target** | Key | System.String | Specifies the distinguished name of the site, domain or organizational unit the GPO is linked to, e.g. `OU=Servers,DC=contoso,DC=com`. |  |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **LinkEnabled** | Write | System.Boolean | Specifies if the link is enabled. New links are enabled by default. |  |
| **Enforced** | Write | System.Boolean | Specifies if the link is enforced. New links are not enforced by default. |  |
| **Order** | Write | System.UInt32 | Specifies the link order (1 is the highest precedence). New links get the lowest precedence by default. |  |
| **Ensure** | Write | System.String | Specifies if the link should be present or absent. Defaults to `Present`. | `Present`, `Absent` |
| **GpoId** | Read | System.String | Returns the unique identifier (GUID) of the GPO. |  |

## Description

This resource is used to link a Group Policy Object (GPO) to a site, a domain
or an organizational unit, to enable, disable or enforce the link, to set the
link order or to remove the link (`New-GPLink`, `Set-GPLink`,
`Remove-GPLink`).

The links of domains and organizational units are read with
`Get-GPInheritance`. Because `Get-GPInheritance` does not support sites, the
links of a site are read from the attribute `gPLink` of the site object.

Every link is a separate resource instance, so a GPO can be linked to any
number of containers and a container can have any number of links. The link
is identified by the GUID of the GPO, therefore renaming the GPO with the
resource [GPO](GPO) does not break the link.

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The GPO must exist, e.g. created with the resource [GPO](GPO).
- The account the LCM runs as must have the permission *Link GPOs* on the
  target container.

## Known issues

- `Order` is a dynamic value: it changes when other links are added to or
  removed from the same container. Only manage `Order` when all links of the
  container are managed by DSC, and use consecutive values starting at 1.
  Otherwise two resources can change each other's order on every run.
- The site must be given by its distinguished name, e.g.
  `CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=contoso,DC=com`.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPLink).

## Examples

### Example 1

This example shows how to link a GPO to two organizational units. The link to
the OU 'Servers' gets the link order 1 (highest precedence), the link to the OU
'Test' is created disabled.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPO ServerBaseline {
            Name = 'Server Baseline'
        }

        GPLink ServerBaselineServers {
            Name      = 'Server Baseline'
            Target    = 'OU=Servers,DC=contoso,DC=com'
            Order     = 1
            DependsOn = '[GPO]ServerBaseline'
        }

        GPLink ServerBaselineTest {
            Name        = 'Server Baseline'
            Target      = 'OU=Test,OU=Servers,DC=contoso,DC=com'
            LinkEnabled = $false
            DependsOn   = '[GPO]ServerBaseline'
        }
    }
}
```

### Example 2

This example shows how to link a GPO to an Active Directory site and enforce the
link, so it can not be blocked by organizational units.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPLink BranchProxy {
            Name     = 'Branch Proxy Settings'
            Target   = 'CN=Berlin,CN=Sites,CN=Configuration,DC=contoso,DC=com'
            Enforced = $true
        }
    }
}
```

### Example 3

This example shows how to remove the link of a GPO from an organizational unit.
The GPO itself is not removed.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPLink LegacyLink {
            Name   = 'Legacy Policy'
            Target = 'OU=Clients,DC=contoso,DC=com'
            Ensure = 'Absent'
        }
    }
}
```
