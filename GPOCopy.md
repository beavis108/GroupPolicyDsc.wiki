## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **TargetName** | Key | System.String | Specifies the display name of the new Group Policy Object (GPO). |  |
| **SourceName** | Required | System.String | Specifies the display name of the GPO that is copied. |  |
| **SourceDomain** | Write | System.String | Specifies the fully qualified domain name of the domain of the source GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **TargetDomain** | Write | System.String | Specifies the fully qualified domain name of the domain of the new GPO. Defaults to the domain of the account the LCM runs as (the computer domain). |  |
| **SourceServer** | Write | System.String | Specifies the domain controller of the source domain. Defaults to the PDC emulator. |  |
| **TargetServer** | Write | System.String | Specifies the domain controller of the target domain. Defaults to the PDC emulator. |  |
| **MigrationTable** | Write | System.String | Specifies the path of a migration table file (`.migtable`). Mainly used when the GPO is copied to another domain. |  |
| **CopyAcl** | Write | System.Boolean | Specifies if the permissions of the source GPO are copied to the new GPO. Defaults to `$false` (the new GPO gets the default permissions). |  |
| **TargetGpoId** | Read | System.String | Returns the unique identifier (GUID) of the new GPO. |  |
| **SourceGpoId** | Read | System.String | Returns the unique identifier (GUID) of the source GPO. |  |

## Description

This resource is used to create a Group Policy Object (GPO) as a copy of
another GPO (`Copy-GPO`), in the same domain or in another domain. A
migration table maps security principals and UNC paths between domains
(`MigrationTable`). `CopyAcl` copies the permissions of the source GPO.

The copy is made once: the resource is in the desired state as soon as a GPO
named `TargetName` exists. Later changes of the source GPO are not copied
again, and the copy can be changed independently.

To keep a GPO synchronized with a reference GPO, back up the reference GPO
with [GPOBackup](GPOBackup) and import the backup with
[GPOImport](GPOImport) in mode `Enforce`.

## Requirements

- Target machine must be a domain member running Windows Server 2012 or
  later (or Windows 10 or later with RSAT).
- The source GPO must exist.
- For a copy across domains a trust between the domains is required, and the
  account the LCM runs as must be able to read the source GPO and to create
  GPOs in the target domain.

## Known issues

- The links of the source GPO are not copied. Use [GPLink](GPLink).

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/GroupPolicyDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+GPOCopy).

## Examples

### Example 1

This example shows how to copy a GPO from the test domain to the production
domain once, using a migration table.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'GroupPolicyDsc'

    node localhost {

        GPOCopy ServerBaseline {
            TargetName     = 'Server Baseline'
            TargetDomain   = 'contoso.com'
            SourceName     = 'Server Baseline'
            SourceDomain   = 'test.contoso.com'
            MigrationTable = 'C:\GPO\test-to-prod.migtable'
        }
    }
}
```
