## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Group Policy Object (GPO). |  |
| **TargetName** | Key | System.String | Specifies the name of the security principal (user, group or computer), e.g. `GPO-Admins` or `CONTOSO\GPO-Admins`. For a computer use the account name, e.g. `SRV01$`. |  |
| **TargetType** | Required | System.String | Specifies the type of the security principal. Well-known groups such as `Authenticated Users` are of type `Group`. | `Computer`, `User`, `Group` |
| **PermissionLevel** | Write | System.String | Specifies the permission level of the security principal. Required when `Ensure` is `Present`. | `GpoRead`, `GpoApply`, `GpoEdit`, `GpoEditDeleteModifySecurity` |
| **Ensure** | Write | System.String | Specifies if the permission should be present or absent. Defaults to `Present`. | `Present`, `Absent` |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **Inherited** | Read | System.Boolean | Returns whether the permission is inherited. |  |
| **TrusteeType** | Read | System.String | Returns the type of the security principal as reported by Group Policy, e.g. `WellKnownGroup`. |  |

## Description

This resource is used to grant, change or remove the permission of a user,
group or computer on a Group Policy Object (GPO) (`Get-GPPermission`,
`Set-GPPermission`).

The permission level is always set exactly (`Set-GPPermission -Replace`).
Without `-Replace`, `Set-GPPermission` never lowers an existing higher
permission, so a configuration with `GpoRead` would never remove an
existing `GpoApply`. With `Ensure = 'Absent'` all permissions of the security
principal are removed (`-PermissionLevel None`).

Every security principal is a separate resource instance. A typical use case
is *security filtering*: remove `GpoApply` from *Authenticated Users*, grant
them `GpoRead` (required since MS16-072) and grant `GpoApply` to a group.

| PermissionLevel | Rights in GPMC |
| --- | --- |
| `GpoRead` | Read |
| `GpoApply` | Read, Apply group policy |
| `GpoEdit` | Read, Write, Create/Delete child objects |
| `GpoEditDeleteModifySecurity` | Edit settings, delete, modify security |

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The GPO must exist, e.g. created with the resource [GPO](GPO).
- The account the LCM runs as must have the permission
  `GpoEditDeleteModifySecurity` on the GPO.

## Known issues

- Denied permissions are ignored. They can only be managed in GPMC.
- Inherited permissions can not be removed with `Ensure = 'Absent'`.
- When `PermissionLevel` is reported as `GpoCustom`, the principal has rights
  that do not match one of the levels. The resource replaces them with the
  configured level.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPPermission).

## Examples

### Example 1

This example shows security filtering: the GPO is only applied to the members of
the group 'Web Servers'. Authenticated Users keep the permission to read the GPO
(required since MS16-072), but are no longer allowed to apply it.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPPermission AuthenticatedUsersRead {
            Name            = 'Web Server Settings'
            TargetName      = 'Authenticated Users'
            TargetType      = 'Group'
            PermissionLevel = 'GpoRead'
        }

        GPPermission WebServersApply {
            Name            = 'Web Server Settings'
            TargetName      = 'Web Servers'
            TargetType      = 'Group'
            PermissionLevel = 'GpoApply'
        }
    }
}
```

### Example 2

This example shows how to delegate the editing of a GPO to a group and how to
remove the permissions of a user.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPPermission GpoEditors {
            Name            = 'Server Baseline'
            TargetName      = 'CONTOSO\GPO-Editors'
            TargetType      = 'Group'
            PermissionLevel = 'GpoEdit'
        }

        GPPermission FormerAdmin {
            Name       = 'Server Baseline'
            TargetName = 'jdoe'
            TargetType = 'User'
            Ensure     = 'Absent'
        }
    }
}
```
