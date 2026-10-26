## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Group Policy Object (GPO) the settings are imported into. The GPO is created when it does not exist. |  |
| **Path** | Required | System.String | Specifies the folder that contains the GPO backups (one sub folder per backup, as created by `Backup-GPO` or GPMC). |  |
| **BackupId** | Write | System.String | Specifies the ID of the backup to import, e.g. `{a2f8c1b5-8f8e-4d7c-9a4e-1c2d3e4f5a6b}`. When not specified, the most recent backup of the GPO `BackupGpoName` is imported. |  |
| **BackupGpoName** | Write | System.String | Specifies the display name of the backed-up GPO. Only used when `BackupId` is not specified. Defaults to `Name`. |  |
| **MigrationTable** | Write | System.String | Specifies the path of a migration table file (`.migtable`) used to map security principals and UNC paths. |  |
| **Mode** | Write | System.String | Specifies when the backup is imported. `Once` imports the backup when the GPO does not exist or contains no settings. `Enforce` imports the backup again whenever the settings of the GPO differ from the backup. Defaults to `Once`. | `Once`, `Enforce` |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **GpoId** | Read | System.String | Returns the unique identifier (GUID) of the GPO. |  |
| **HasSettings** | Read | System.Boolean | Returns whether the GPO contains settings (version of the computer or user configuration greater than 0). |  |
| **SettingsMatch** | Read | System.Boolean | Returns whether the settings of the GPO match the settings of the backup. Only evaluated when `Mode` is `Enforce`. |  |

## Description

This resource is used to import the settings of a GPO backup into a Group
Policy Object (GPO) (`Import-GPO`). The GPO is created when it does not exist
(`-CreateIfNeeded`). A migration table can be used to map security principals
and UNC paths between domains (`MigrationTable`).

The backup is selected by `BackupId` or, when `BackupId` is not specified, as
the most recent backup of the GPO `BackupGpoName` (defaults to `Name`) in the
folder `Path` - the same backup `Import-GPO -BackupGpoName` would use.

| Mode | The backup is imported when ... |
| --- | --- |
| `Once` (default) | the GPO does not exist or contains no settings. Later changes made in GPMC are kept. |
| `Enforce` | the settings of the GPO differ from the backup. Changes made in GPMC are overwritten. |

In mode `Enforce` the settings are compared with `Get-GPOReport -ReportType
Xml` against the report `gpreport.xml` that every backup contains. Only the
settings (extension data) of the computer and user configuration are
compared - not the name, the version, the permissions, the links or the
WMI filter of the GPO.

Links, permissions, status and WMI filter are managed with the resources
[GPLink](GPLink), [GPPermission](GPPermission) and [GPO](GPO).

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The account the LCM runs as must be able to read `Path` and
  `MigrationTable`. The LCM runs as `SYSTEM`, so a network share must grant
  read access to the computer account of the node.
- The account the LCM runs as must be allowed to create and edit GPOs.

## Known issues

- Do not combine `Mode = 'Enforce'` with a `MigrationTable`. The migration
  table changes the imported settings, so they never match the backup and the
  backup is imported on every consistency check. Use `Mode = 'Once'` instead.
- Do not combine `Mode = 'Enforce'` with the resources
  [GPRegistryValue](GPRegistryValue) or
  [GPPrefRegistryValue](GPPrefRegistryValue) on the same GPO - the resources
  would undo each other's changes.
- Every import increases the version of the GPO and makes all clients process
  the GPO again.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPOImport).

## Examples

### Example 1

This example shows how to import the most recent backup of the GPO 'Server
Baseline' from a file share once, using a migration table to map the security
principals of the source domain. Later changes made in GPMC are kept.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPOImport ServerBaseline {
            Name           = 'Server Baseline'
            Path           = '\\fs01.contoso.com\GPOBackup$'
            MigrationTable = '\\fs01.contoso.com\GPOBackup$\contoso.migtable'
            Mode           = 'Once'
        }
    }
}
```

### Example 2

This example shows how to keep a GPO in line with a security baseline backup
(for example the Microsoft Security Compliance Toolkit). The backup is imported
again whenever the settings of the GPO differ from the backup.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPOImport MemberServerBaseline {
            Name          = 'MSFT Windows Server 2025 - Member Server'
            Path          = 'C:\Baselines\Windows Server 2025\GPOs'
            BackupGpoName = 'MSFT Windows Server 2025 - Member Server'
            Mode          = 'Enforce'
        }

        GPLink MemberServerBaseline {
            Name      = 'MSFT Windows Server 2025 - Member Server'
            Target    = 'OU=Servers,DC=contoso,DC=com'
            DependsOn = '[GPOImport]MemberServerBaseline'
        }
    }
}
```

### Example 3

This example shows the GroupPolicyDsc equivalent of the resource
xGroupPolicyImport of the module xGroupPolicy: the GPO is created and imported
from a backup, linked to two organizational units and the group 'GPO-Admins'
gets the permission to edit the GPO. The resources run with a domain account,
because the computer account of the node is usually not allowed to create GPOs.

```powershell
configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $Credential
    )

    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPOImport Baseline {
            Name                 = 'Baseline'
            Domain               = 'contoso.com'
            Path                 = 'C:\GPO\Baseline'
            MigrationTable       = 'C:\GPO\ALLGPO.migtable'
            PsDscRunAsCredential = $Credential
        }

        foreach ($ou in @('OU=Servers,DC=contoso,DC=com', 'OU=Clients,DC=contoso,DC=com'))
        {
            GPLink "Baseline_$($ou.Split(',')[0].Substring(3))" {
                Name                 = 'Baseline'
                Domain               = 'contoso.com'
                Target               = $ou
                PsDscRunAsCredential = $Credential
                DependsOn            = '[GPOImport]Baseline'
            }
        }

        GPPermission BaselineAdmins {
            Name                 = 'Baseline'
            Domain               = 'contoso.com'
            TargetName           = 'GPO-Admins'
            TargetType           = 'Group'
            PermissionLevel      = 'GpoEditDeleteModifySecurity'
            PsDscRunAsCredential = $Credential
            DependsOn            = '[GPOImport]Baseline'
        }
    }
}
```
