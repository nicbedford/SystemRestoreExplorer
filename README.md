# System Restore Explorer

[![Platform: Windows](https://img.shields.io/badge/platform-Windows-blue?logo=windows&logoColor=white)](#requirements)
[![.NET Framework 3.5](https://img.shields.io/badge/framework-.NET%20Framework%203.5-512BD4?logo=dotnet&logoColor=white)](#requirements)
[![MIT License](https://img.shields.io/badge/license-MIT-green)](InstallSystemRestoreExplorer/license.rtf)
[![Unmaintained](https://img.shields.io/badge/status-unmaintained-orange)](#system-restore-explorer)

Browse and recover individual files from Windows System Restore points without performing a full system restore.

> This is a legacy project and is no longer actively maintained. It was designed for Windows Vista and later; Windows XP is not supported. Compatibility with current Windows releases is not guaranteed. Use the delete feature carefully: removing a restore point is permanent and removes that recovery option.

## What it does

System Restore Explorer lets you inspect the restore points on a Windows computer and work with them individually:

- **Browse files:** Mount a restore point and open it in File Explorer to find and copy files.
- **Unmount safely:** Remove the temporary mount when you are finished. This does not delete the restore point.
- **Free disk space:** Delete a selected restore point if you no longer need it.
- **See restore-point details:** Review creation dates, descriptions, and the space used by shadow storage.

The application uses the Windows Volume Shadow Copy Service (VSS), through the [AlphaVSS library](https://github.com/alphaleonis/alphavss), to access restore point snapshots.

![System Restore Explorer showing available restore points](assets/system-restore-explorer.png)

## Requirements

- Windows Vista or newer. Windows XP is explicitly unsupported.
- Microsoft .NET Framework 3.5.
- Administrator privileges. The application requests elevation because it accesses and manages system restore data.
- Existing System Restore points to browse.

## Getting started

1. Install and launch System Restore Explorer.
2. Select a restore point from the list.
3. Choose **Mount** to open its contents in File Explorer, then copy the files you need.
4. Choose **Unmount** when finished. Unmounting removes the temporary mount, not the restore point.

![A mounted restore point open in File Explorer](assets/mounted-restore-point.png)

To remove a restore point, select it and choose **Delete**. This action cannot be undone through the application.

## Building from source

Open [SystemRestoreExplorer.sln](SystemRestoreExplorer.sln) in Visual Studio with .NET Framework 3.5 targeting support. The solution includes the Windows Installer project, which uses WiX Toolset 3.x. [AlphaVSS](https://github.com/alphaleonis/alphavss) assemblies are included in [`References/`](References/).

## License

The project is licensed under the MIT License. See the [installer license file](InstallSystemRestoreExplorer/license.rtf), which also contains the [AlphaVSS](https://github.com/alphaleonis/alphavss) license notice.
