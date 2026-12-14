# Move to your new PC with Syncro: user guide

*Guide for Syncro version 1.26.12141, the same content as the help built into the app.*

> [!TIP]
> The pictures use example names: **OLD-LAPTOP**, **NEW-LAPTOP** and the user **anna.svensson**. You'll see your own PC names.

## Contents

- [What Syncro does](#what-syncro-does)
- [Install Syncro](#install-syncro)
- [Before you start](#before-you-start)
- [Connect the PCs: fastest first](#connect-the-pcs-fastest-first)
- [Step 1. Open Syncro on the old PC](#step-1-open-syncro-on-the-old-pc)
- [Step 2. Type the code on the new PC](#step-2-type-the-code-on-the-new-pc)
- [Step 3. Check the direction and what should move](#step-3-check-the-direction-and-what-should-move)
- [Step 4. Choose your folders](#step-4-choose-your-folders)
- [Step 5. Check your applications](#step-5-check-your-applications)
- [Step 6. Let it run](#step-6-let-it-run)
- [Step 7. Read the report](#step-7-read-the-report)
- [After the move: your checklist](#after-the-move-your-checklist)
- [Save to a file, restore later](#save-to-a-file-restore-later)
- [If something goes wrong](#if-something-goes-wrong)
- [Getting help and reporting problems](#getting-help-and-reporting-problems)

---

## What Syncro does

Syncro copies your files, your settings and most of your applications from your old PC to your new one, so the new PC looks and works like the old one. You run it on both PCs at the same time and the data goes straight from one to the other, over your network or a cable.

No second PC at hand, or Windows is about to be reinstalled? Syncro can also save your PC to a USB drive or a network folder and put it back later: see [Save to a file, restore later](#save-to-a-file-restore-later).

Nothing on the old PC is changed or deleted. If something goes wrong on the new PC, Syncro can undo the whole move.

## Install Syncro

Do this on **both** PCs, the old one and the new one. Both need **the same version**.

1. Open the [Releases page](https://github.com/IC-TechDev/syncro-releases/releases) and download **`Syncro_<version>.msi`** from the newest release.
2. Double-click the downloaded file. Setup asks for administrator rights. Accept, then follow the steps to the end.
3. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. These test builds aren't signed with a publicly trusted certificate yet.
4. When setup finishes, Syncro is in the **Start menu**. It also installs a background service, the *Syncro Engine*, that does the actual work.

No separate .NET install is needed. You don't need the Policy Manager or Policy Server installers to test a migration: they're for IT administrators (see the [README](../README.md)).

## Before you start

- Syncro is installed on both PCs, **the same version**.
- Sign in with **your own account** on both PCs. Your things go to the same account on the new PC.
- Plug both PCs into power, keep the lids open and connect them: see [Connect the PCs](#connect-the-pcs-fastest-first) below.
- Let **OneDrive** finish syncing (a green tick or a cloud on its icon). Files already in OneDrive aren't copied: they come back when you sign in to OneDrive on the new PC.
- Save your work and **close your programs on both PCs**: Outlook, Teams, your browser and programs such as AutoCAD.
- Keep the files you want **on the PC itself**: Desktop, Documents, Pictures and folders on the C: drive. Network drives such as H: stay on the server.
- Depending on how much you have, the move takes from half an hour to a few hours.

> [!IMPORTANT]
> This is a test build. Test on PCs whose data is backed up.

## Connect the PCs: fastest first

Syncro sends everything straight from one PC to the other, so the connection between them sets the pace. Choose the first one you can, in this order:

### 1. A USB-C Thunderbolt cable between the PCs (fastest)

Plug one Thunderbolt cable into both PCs. Windows makes a direct network between the two by itself (Thunderbolt networking), at up to 20 Gb/s, with nothing else sharing it. Look for the **lightning-bolt symbol** next to the USB-C port on both PCs and on the cable: an ordinary USB-C charging cable won't do.

![A USB-C Thunderbolt cable straight between the old and the new PC.](images/connect-1-thunderbolt.jpg)
*Picture 1. A USB-C Thunderbolt cable straight between the old and the new PC.*

### 2. Both PCs on the wired network

Plug both PCs into the network with a network cable, or into their docking stations. A wired network is steady and fast, about 1 Gb/s: around 15 to 20 minutes for 100 GB.

![Both PCs plugged into the same wired network.](images/connect-2-wired.jpg)
*Picture 2. Both PCs plugged into the same wired network.*

### 3. Wi-Fi (slowest)

Wi-Fi works, but it is usually several times slower than a cable and its speed changes as you move or as others use it. Keep both PCs plugged into power, close to the Wi-Fi access point, and on the same Wi-Fi network.

![Both PCs on the same Wi-Fi network.](images/connect-3-wifi.jpg)
*Picture 3. Both PCs on the same Wi-Fi network.*

> [!TIP]
> Using a cable while the PCs are also on Wi-Fi? Turn Wi-Fi off on both PCs before you start, so everything goes through the cable.

## Step 1. Open Syncro on the old PC

On the **old PC**, open Syncro from the Start menu. It shows a **six-character code** and waits. Leave it on this screen.

![The old PC shows its code and waits.](images/old-1-code.png)
*Picture 4. The old PC shows its code and waits.*

## Step 2. Type the code on the new PC

On the **new PC**, open Syncro. Type the old PC's code under **enter the code shown on the old PC** and click **Connect**. The new PC shows a code of its own too: you can ignore it.

> [!IMPORTANT]
> Always type the code **on the new PC**. The PC where you type it is the one that receives.

![On the new PC, type the code the old PC shows.](images/new-1-enter-code.png)
*Picture 5. On the new PC, type the code the old PC shows.*

When the PCs find each other, the new PC says **Found** and the old PC's name. Click **Next**. From here on, you only use the new PC.

![Connected.](images/new-2-connected.png)
*Picture 6. Connected.*

### Meanwhile, on the old PC

The old PC switches to **Controlled from** the new PC's name. There is nothing to click on it: it packs and sends your things by itself and shows how far it is.

![The old PC works on its own.](images/old-2-following.png)
*Picture 7. The old PC works on its own.*

## Step 3. Check the direction and what should move

Syncro counts the files on both PCs. On the new PC, **Receive on this PC** is selected. Then choose what should move:

- **Everything**: files, settings and applications.
- **Files and settings, no applications**: for when IT installs your applications.
- **Files only**: files and folders, nothing else.

A program on the new PC that has your files open, such as your browser, is closed for a moment during the move and opened again.

> [!WARNING]
> **Wrong way round?** If Syncro warns about the direction, the new PC has more data than the old one, so the code was probably typed on the old PC. Close Syncro on both PCs and start again, typing the code on the new PC.

![Receive on this PC, and what should move.](images/new-3-confirm.png)
*Picture 8. Receive on this PC, and what should move.*

## Step 4. Choose your folders

- Desktop, Documents, Pictures, Music, Videos, your Start menu, and your app settings are ticked. Untick anything you don't want.
- Folders on the C: drive, such as `C:\Projects`, are listed below. Folders that look like temporary files aren't ticked.
- **Change destination** puts a folder somewhere else on the new PC, for example on a D: drive.
- Files in OneDrive come back from the cloud, so they aren't copied.

![What moves, with the size of each folder.](images/new-4-what-moves.png)
*Picture 9. What moves, with the size of each folder.*

## Step 5. Check your applications

Syncro looks at every application on the old PC and shows what happens to each one:

| Status | What it means |
|---|---|
| **Will migrate** | Moves with its settings. |
| **Needs reactivation** | Moves, but asks you to sign in or activate it again on the new PC. |
| **Installed from its installer** | Installed fresh, then your settings are added. |
| **Already up to date** | The new PC already has it; only your settings move. |
| **Won't move** | Shown with the reason, for example security software, parts of Windows, or programs your IT department installs for everyone. |

Untick anything you don't want, then click **Start transfer**.

![Applications: what moves and what doesn't.](images/new-5-applications.png)
*Picture 10. Applications: what moves and what doesn't.*

## Step 6. Let it run

The screen shows both PCs, the speed, how much has moved, the time left and how long it has been running (the report says how long it took in all). The six steps show where Syncro is: **analysing, packing, transferring, putting files and settings in place, setting up applications, and finishing**. The circle shows how far the current step has got; a step with nothing to count shows how long it has been going.

> [!IMPORTANT]
> Don't shut down, restart or close the lid of either PC until the report appears. You can keep using the new PC for light work.

![Transferring.](images/new-6-transfer.png)
*Picture 11. Transferring.*

![Putting your files and settings in place.](images/new-7-applying.png)
*Picture 12. Putting your files and settings in place.*

**Cancel transfer** stops safely: nothing on the new PC is changed, and what already arrived is kept so you can continue later.

## Step 7. Read the report

When everything is in place, the report opens:

- **Items that need your attention** are grouped by reason, each with what to do. For example, a file another program had open.
- **Applications**: how many moved, which need you to sign in or activate them again, and any that didn't move.
- **Restart to finish**: a few files were open in a program and are put in place when the PC restarts. Save your work and click **Restart now**, or restart later.
- **Set your default apps again**: Windows only lets you choose these yourself. **Open in Settings** goes straight to the right page.
- **Reconnect your SharePoint libraries**: the libraries and folders you synced with OneDrive on the old PC. Their files weren't copied: they come back from SharePoint. Sign in to OneDrive first, then click **Sync** (OneDrive starts at once) or **Open in SharePoint** (click Sync in the browser), or **Reconnect all**.

**Undo this migration** puts the new PC back exactly as it was. **Keep it and delete the backups** confirms the move and frees the space.

![The report.](images/new-8-report.png)
*Picture 13. The report.*

## After the move: your checklist

- [ ] Restart the new PC if the report asks you to.
- [ ] Open OneDrive and sign in. Wait until your files have synced.
- [ ] Reconnect your SharePoint libraries from the report, if it lists any. They come back into the same folders as before.
- [ ] Open Outlook and Teams and sign in. Outlook may take a while to download your mail.
- [ ] Open the applications you use most. Some ask you to sign in or activate again; the report shows which.
- [ ] Set your default apps again from the report.
- [ ] Open your browser: bookmarks and saved passwords should be there. Some websites ask you to sign in again.
- [ ] Check your most important files and folders.
- [ ] When everything is there, click **Keep it and delete the backups** in the report.

> [!IMPORTANT]
> **Keep the old PC** until you have checked everything.

> [!TIP]
> If your taskbar still looks like a new PC's, sign out and sign in again.

## Save to a file, restore later

Use this when the new PC isn't there yet, or before Windows is reinstalled. Syncro saves your files, settings and applications in one folder, locked with a password you choose. Later, on the new PC or on this one after the reinstall, Syncro puts everything back.

### Save

1. Plug in a USB drive formatted **exFAT or NTFS**, with room for your files, or have a network folder ready.
2. Open Syncro and, under **No second PC at hand?**, click **Save this PC to a file**.
3. Choose your folders and applications, as for a move to another PC.
4. Under **Save to**, choose the drive (or **Browse** to a network folder). The C: drive can't be chosen: a reinstall erases it.
5. Type a password of **at least 12 characters**, twice, and click **Save**.

![Save to: the drive and the password.](images/file-1-save-to.png)
*Picture 14. Save to: the drive and the password.*

> [!CAUTION]
> Keep the password somewhere safe. Without it the saved file can't be opened, by you or by IT. **Nobody can recover it.**

![Saving to the USB drive.](images/file-2-saving.png)
*Picture 15. Saving to the USB drive.*

If saving stops (the drive was unplugged, the PC restarted), save again to the same folder with the same password: it continues where it stopped. The report says where the file is and what was left out. Nothing on this PC is changed.

![Saved.](images/file-3-saved.png)
*Picture 16. Saved.*

### Restore

1. On the new PC, or after Windows is reinstalled, [install Syncro](#install-syncro) and sign in with your own account.
2. Plug in the drive and open Syncro. Click **Restore from a saved file**.
3. Pick the saved migration (Syncro finds it on the drive by itself, or click **Browse**). Type the password and click **Open**.
4. Choose what to put back: everything is ticked. Applications already on this PC are left as they are.
5. Click **Restore** and let it run. The report opens when everything is in place, with **Undo** if you change your mind.

![The saved file, opened with its password.](images/file-4-saved-file.png)
*Picture 17. The saved file, opened with its password.*

![Applications in the saved file.](images/file-5-restore-apps.png)
*Picture 18. Applications in the saved file.*

![Restoring.](images/file-6-restoring.png)
*Picture 19. Restoring.*

> [!TIP]
> The restore needs about twice the saved file's size free on this PC: the screen says how much. A file saved by a newer Syncro can't be restored until this PC has that version or a later one.

> [!WARNING]
> **Keep the drive safe.** The file is encrypted, but it holds everything from your PC. Keep the drive with you, and delete the folder once you've checked that everything is back.

## If something goes wrong

### The connection drops

Both PCs reconnect by themselves and continue where they stopped. Check the cable or the network; you don't need to do anything else.

![Reconnecting by itself.](images/new-10-reconnecting.png)
*Picture 20. Reconnecting by itself.*

### A PC restarted, or Syncro was closed

Open Syncro on both PCs again. The old PC shows the same code. Type it on the new PC and click **Continue the transfer**: only what's missing is sent. A stopped transfer is kept for 7 days.

![Continue where it stopped.](images/new-9-resume.png)
*Picture 21. Continue where it stopped.*

### Other problems

| What you see | What to do |
|---|---|
| The PCs don't find each other | Check that both are on the same network (not a guest Wi-Fi) and that you typed the code on the new PC. Connecting them with a network cable also works. |
| "The Syncro Engine service is not installed or not running" | Restart the PC and open Syncro again. If you still see it, reinstall Syncro and [report it](#getting-help-and-reporting-problems). |
| Syncro warns about the direction | Close Syncro on both PCs and start again, typing the code on the new PC. |
| Not enough free space | Syncro stops before changing anything. Untick large folders under **What moves**, or free up space on the new PC. |
| It's slow (under about 30 MB/s) | Use a network cable instead of Wi-Fi, and avoid heavy work on the old PC while it packs. |
| "In use by another program" in the report | Close that program on the old PC and copy the file yourself, for example with a USB stick. |
| "The password is wrong, or the saved copy is damaged" | Check the password: capital letters count. If it's right, the folder was changed or only partly copied: save again from the old PC. |
| A drive can't be chosen under **Save to** | It's the C: drive, it's formatted FAT32 (which can't hold files of 4 GB or more), or it's full. Use another drive, or format it exFAT (that erases it). |
| "Windows didn't allow" or "access denied" in the report | Security software may have blocked it. Report it with the log (see below). |

## Getting help and reporting problems

[Open an issue](https://github.com/IC-TechDev/syncro-releases/issues/new) and include:

- the Syncro version and the Windows version of both PCs
- both PC names and how they were connected (Thunderbolt, wired network, Wi-Fi)
- what you did, what you saw, and what is missing or not working
- screenshots, and the report if you got that far
- **Syncro's log** from each PC: `C:\ProgramData\Syncro\Logs` (the file named with today's date)
