## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Target** | Key | System.String | Specifies the distinguished name of the domain or organizational unit, e.g. `OU=Servers,DC=contoso,DC=com`. |  |
| **IsBlocked** | Required | System.Boolean | Specifies if the inheritance of GPOs from parent containers is blocked (`$true`) or not (`$false`). |  |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the container. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **ContainerType** | Read | System.String | Returns the type of the container, `Domain` or `OU`. |  |
| **GpoLinks** | Read | System.String[] | Returns the display names of the GPOs linked directly to the container. |  |
| **InheritedGpoLinks** | Read | System.String[] | Returns the display names of all GPOs that apply to the container, including inherited ones. |  |

## Description

This resource is used to block or unblock the inheritance of Group Policy
Objects from parent containers for a domain or an organizational unit
(`Get-GPInheritance`, `Set-GPInheritance`).

When inheritance is blocked, GPOs linked to parent containers are not applied
to the container, except links that are enforced (see the property
`Enforced` of the resource [GPLink](GPLink)).

Every container is a separate resource instance with the distinguished name
of the container as key.

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The container must exist.

## Known issues

- Sites are not supported, because inheritance can not be blocked for a site.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPInheritance).

## Examples

### Example 1

This example shows how to block the inheritance of GPOs for two organizational
units and to make sure it is not blocked for a third one.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        foreach ($ou in @('OU=Kiosk,DC=contoso,DC=com', 'OU=Lab,DC=contoso,DC=com'))
        {
            GPInheritance "Block_$($ou.Split(',')[0].Substring(3))" {
                Target    = $ou
                IsBlocked = $true
            }
        }

        GPInheritance Servers {
            Target    = 'OU=Servers,DC=contoso,DC=com'
            IsBlocked = $false
        }
    }
}
```
