# Syncro — test builds

Syncro moves a user's programs, settings and files from an old Windows PC to a new one.

This repository only hosts **installers for testing**. Download the newest build (the top one) from the
[**Releases page**](https://github.com/IC-TechDev/syncro-releases/releases).

> 📖 **New to Syncro? Read the [step-by-step user guide with pictures](docs/user-guide.md)**: installing,
> connecting the PCs, every screen of the move, the report, saving to a file, and troubleshooting.

## Which installer do I need?

If you're just testing a PC-to-PC migration, you only need **Syncro**.

### Syncro — `Syncro_<version>.msi`
**Install on:** both PCs, the old one (source) and the new one (destination). **Required.**

The migration app itself. It connects the two PCs, lets you choose what to bring over
(user files, settings and installed programs), transfers everything, then checks each program
on the new PC and gives you a report of what moved, what was skipped and why.
It installs the Syncro app plus a background engine service that does the actual work.

### Syncro Policy Manager — `SyncroPolicyManager_<version>.msi`
**Install on:** one IT administrator's PC. **Optional.**

A tool for IT admins to decide how Syncro treats programs across the organisation. It lists the
programs installed on the PC it runs on and shows what Syncro would do with each (move it,
exclude it, protect it). From that list the admin can exclude programs, allow them, or create app
profiles, then save the result as a signed policy and publish it to the Policy Server.

### Syncro Policy Server — `SyncroPolicyServer_<version>.msi`
**Install on:** a server reachable by the PCs you migrate. **Optional.**

Stores the policy published from Policy Manager and hands it out to every PC running Syncro.
Each PC's Syncro engine automatically downloads the latest policy, so all migrations follow the
same rules without anyone configuring PCs one by one. If the server can't be reached, a PC keeps
using the last policy it received.

| Installer | Who needs it | Where it goes |
|---|---|---|
| Syncro | Every tester | Old PC **and** new PC |
| Policy Manager | IT admins testing central policy | Admin's PC |
| Policy Server | IT admins testing central policy | A server |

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
- Syncro's log from each PC: `C:\ProgramData\Syncro\Logs` (the file named with today's date)

> These are pre-release builds intended for testing. Test on machines whose data is backed up.
