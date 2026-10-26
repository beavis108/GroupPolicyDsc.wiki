## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Specifies the display name of the Group Policy Object (GPO) that is backed up. |  |
| **Path** | Key | System.String | Specifies the backup folder, e.g. `\\fs01\GPOBackup$`. The folder is created when it does not exist. |  |
| **Comment** | Write | System.String | Specifies the comment of new backups. |  |
| **Domain** | Write | System.String | Specifies the fully qualified domain name of the domain of the GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **Server** | Write | System.String | Specifies the domain controller to contact. Defaults to the PDC emulator. |  |
| **GpoId** | Read | System.String | Returns the unique identifier (GUID) of the GPO. |  |
| **LatestBackupId** | Read | System.String | Returns the ID of the most recent backup of the GPO in `Path`. |  |
| **LatestBackupTime** | Read | System.String | Returns the time (UTC) of the most recent backup of the GPO in `Path`. |  |
| **BackupCurrent** | Read | System.Boolean | Returns whether the most recent backup contains the current version of the GPO. |  |

## Description

This resource is used to make sure a current backup of a Group Policy Object
(GPO) exists in a backup folder (`Backup-GPO`).

The resource is in the desired state when the most recent backup of the GPO
in `Path` contains the current version of the GPO. The version numbers of the
computer and user configuration (Active Directory and SYSVOL) are compared
with the versions in the report `gpreport.xml` of the backup. Every change of
a setting increases these numbers, so a new backup is created after every
change of the settings - and only then.

The backups can be imported with the resource [GPOImport](GPOImport), for
example to synchronize a GPO into another domain or as a reference for a
restore.

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The GPO must exist.
- The account the LCM runs as must be able to read the GPO and to write to
  `Path`. The LCM runs as `SYSTEM`, so a network share must grant write
  access to the computer account of the node.

## Known issues

- Old backups are not removed. Remove them with a scheduled task or a
  retention policy of the file server.
- Changes of the permissions, the links or the WMI filter do not change the
  version of the GPO and therefore do not create a new backup.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPOBackup).

## Examples

### Example 1

This example shows how to keep a current backup of two GPOs on a file share. A
new backup is only created when the settings of a GPO have changed since its
last backup.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        foreach ($gpoName in @('Default Domain Policy', 'Server Baseline'))
        {
            GPOBackup "Backup_$($gpoName -replace '\W', '')" {
                Name    = $gpoName
                Path    = '\\fs01.contoso.com\GPOBackup$'
                Comment = 'Created by DSC'
            }
        }
    }
}
```
