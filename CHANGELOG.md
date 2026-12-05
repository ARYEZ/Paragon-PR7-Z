# Changelog

## 0.6.6

- **The header shows the PR7-Z mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.6.5

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.6.4

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.6.3

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.6.2

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.6.1

- The family's list knows the newest apps (PR7-HB, PR7-FS, PR7-AR, PR7-WM), so links between apps and Check for Updates find them.

## 0.6.0

- **AURORA**, the family's light finish: View > Finish switches between OBSIDIAN and AURORA. Keys, menus and buttons stay dark in both, as in the other family apps.
- **One finish for the whole family**: the choice is shared (HKCU\Software\Paragon\Family), so switching it in any family app switches every open one within two seconds, and new ones start in it.

## 0.5.1

- Knows the whole family: PR7-DU, PR7-CB, PR7-IS, PR7-PM and PR7-SM are in its list of family apps (their permanent install IDs), so the family links find them when they're installed.

## 0.5.0

- **Edit (F4) uses PR7-W** when it's installed. The Editor option's new default, Automatic, means PR7-W, else Notepad (7-Zip's default); an editor you chose yourself still wins.
- **Check for Updates knows PR7-U**, the family installer. When it's installed, the update window has **Update All in PR7-U**, and a check by hand that finds PR7-Z up to date offers to open PR7-U for the rest of the family.

## 0.4.0

- **Check for updates**: a few seconds after starting (at most once a day) PR7-Z asks GitHub whether a newer release is out; if so, a note offers What's new, Install Now (downloads with progress, installs over this copy, and PR7-Z reopens), Later or Skip This Version. "Help > Check for Updates" checks by hand. Only the app's name is sent.
- When PR7-E is the folder app (its "Use PR7-E for Folders"), Extract and Extract to "...\" open the extracted folder in PR7-E; otherwise nothing opens, as in 7-Zip.

## 0.3.0

- Installer, `PR7-Z-Setup-<version>.exe` (Inno Setup): installs for the current user (no admin
  rights) into %LOCALAPPDATA%\Programs\PR7-Z, adds a Start menu entry, and turns on the Explorer
  right-click menu and "Open with" (both ticked by default; optional desktop shortcut). Shown in
  Windows' Installed apps; uninstalling removes the menu and "Open with" too. Upgrades in place.
- The menu DLL that Explorer loads is now a per-user copy named by its content
  (%LOCALAPPDATA%\Paragon\PR7-Z\shellext\PR7ZShell-<hash>.dll), so updating PR7-Z never has to
  overwrite a file Explorer has locked or restart Explorer, and the menu keeps working if the
  program folder moves. Old copies are removed once Explorer lets go of them.
- `--register-menu`, `--unregister-menu`, `--register-open-with`, `--unregister-open-with`.
- CI installs the real setup silently, checks files, shortcut, uninstall entry, menu registration and
  the installed DLL's menu, then uninstalls and checks everything is gone.

## 0.2.0

- Explorer right-click menu like 7-Zip's, as a shell extension (`PR7ZShell.dll`, `shellext/`): Open
  archive, Open archive > (*, #, #:e, 7z, zip, cab, rar, iso, tar, wim), Extract files..., Extract Here,
  Extract to "name\", Test archive, Add to archive..., Compress and email..., Add to "name.7z" /
  "name.zip", Compress to "name.7z" / "name.zip" and email, CRC SHA > (CRC-32 ... SHA-512, BLAKE2sp, *).
  Real file names in the items, 7-Zip's "_2" when a name is taken, extract/test items only on
  archives, every selected file in one launch (a list file for very large selections).
- Tools > Options: "Integrate PR7-Z to shell context menu", "Cascaded context menu" and a checkbox per
  menu item, as on 7-Zip's 7-Zip tab. The basic fixed-text menu remains when the DLL isn't present.
- Compress and email (Simple MAPI: the default email program opens with the archive attached).
- Open a file as a chosen archive type (`--open-as`, 7-Zip's -t); extract and test keep the type.
- New command-line actions: --add-to, --add-to-email, --add-email, --extract-into, --open-as,
  --hash:METHOD, --files-from.

## 0.1.0

First version.

- 7-Zip File Manager's window: menus, toolbar (Add, Extract, Test, Copy, Move, Delete, Info),
  address bar, list with 7-Zip's columns (folders first), status bar, keyboard shortcuts.
- Browse folders, drives, and archives as folders (nested archives, flat view, typed paths into
  archives); open files with their app; edit files inside archives and update the archive.
- Add to Archive with all of 7-Zip's options (format, level, method, dictionary, word size, solid
  block, threads, volumes, parameters, update and path modes, SFX, shared files, delete after,
  AES-256 with encrypted names); Extract (path and overwrite modes, password, eliminate root
  folder); Test; delete and rename inside archives; new folders in archives; drag and drop both
  ways.
- Progress window (elapsed / remaining, speed, sizes, current file; Background, Pause, Cancel);
  7-Zip's Confirm File Replace and password questions, answered back to the engine.
- Copy / Move / Delete (Recycle Bin) / Rename / New folder / New file on disk; CRC / SHA checksums;
  split and combine files; favorites; folders history; benchmark; properties.
- Explorer right-click submenu and "Open with" (per user), with several selected files collected
  into one dialog.
- Paragon OBSIDIAN look (family palette and gradient, Inter, piano-black keys, PR7-Z mark and icon).
- Engine: bundled official 7-Zip 26.01 (7z.exe, 7z.dll, 7z.sfx).
