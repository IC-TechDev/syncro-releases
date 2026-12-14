# Syncro — test builds

Syncro moves a user's programs, settings and files from an old Windows PC to a new one.

This repository only hosts **installers for testing**. Download the newest build (the top one) from the
[**Releases page**](https://github.com/IC-TechDev/syncro-releases/releases).

## Which installer do I need?

| Installer | Install it on | Needed? |
|---|---|---|
| `Syncro_<version>.msi` | **Both** PCs: the old one (source) and the new one (destination) | Yes |
| `SyncroPolicyManager_<version>.msi` | One administrator's machine, to define which apps are migrated, excluded or allowed | Optional (IT admins) |
| `SyncroPolicyServer_<version>.msi` | A server that distributes the policy to PCs | Optional (IT admins) |

If you're just testing a PC-to-PC migration, you only need **Syncro**.

## Install

1. Download the `.msi` from the latest release.
2. Double-click it and follow the setup. Administrator rights are required.
3. **"Windows protected your PC" warning:** these test builds aren't signed with a publicly trusted certificate yet, so SmartScreen may warn you. Click **More info → Run anyway**.

No separate .NET install is needed.

## Verify the download (optional)

Every release lists a SHA256 checksum for each file. To check it in PowerShell:

```powershell
Get-FileHash .\Syncro_<version>.msi -Algorithm SHA256
```

The value should match the one in the release notes.

## Reporting problems

Open an [issue](https://github.com/IC-TechDev/syncro-releases/issues) with:

- the Syncro version (on the release page or in the app)
- the Windows version of both PCs
- what you did, what you expected, and what happened
- screenshots and the migration report, if you have them

> These are pre-release builds intended for testing. Test on machines whose data is backed up.
