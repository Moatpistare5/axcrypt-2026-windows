<p align="center"><img src="screenshots/logo.png" alt="AxCrypt 2026 logo" width="96"></p>
<h1 align="center">AxCrypt 2026</h1>
<p align="center">File and folder encryption for Windows that works from the Explorer right-click menu with AES keys, secure delete and cloud sync</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-Apache-2.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-9.0.0.95-informational">
</p>

<p align="center">
  <a href="https://software-expert.cc/download_axcrypt-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

AxCrypt 2026 is the current Windows build of Axantum Software AB's file encryption tool, version 9.0.0.95, updated on 29 May 2026 as a 116.15 MB installer for 32-bit and 64-bit Windows 7 through 11. It encrypts individual files and whole folders with AES while leaving the rest of the disk untouched, and it hooks into Explorer so the entire workflow starts from a right-click.

The main window lists recently secured files with the date they were encrypted and the algorithm used, and the sidebar splits the list into Recent Files and Secured Folders. Right-clicking any file in Explorer shows the AxCrypt commands: Secure, which prompts for a password and encrypts in place, and Open or Decrypt, which asks for the password and restores the original file. Folders can be added as secured folders, where files stay encrypted at rest and open on demand for approved apps; the menu also holds Stop securing, Rename to original, Share keys, Secure Delete and Clear Recent Files.

Keys are the part that makes it usable with other people. Every encrypted file gets its own AES key, wrapped by your password, and the Share keys command lets a second person open the file without sending the password itself. The program keeps a local key file and a password vault, can sync encrypted files through Dropbox, Google Drive or OneDrive without the cloud provider seeing plain data, keeps old versions of changed files, and offers file shredding for deletion beyond recovery. The interface ships in English, German, Spanish, French and Italian. This repository covers the Windows edition: requirements, feature tour, steps, real interface screenshots and a short FAQ. The button above leads to our own download page.

## Screenshots

![AxCrypt window showing the recent files list with date accessed, date modified and encryption algorithm columns](screenshots/axcrypt-2026-vault.png)

![AxCrypt window with the context menu open showing Secure, Stop Securing, Anonymous Rename, Secure Delete and Options](screenshots/axcrypt-2026-menu.png)

<p align="center">
  <a href="https://software-expert.cc/download_axcrypt-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## What's inside

- **Explorer right-click encryption:** Secure and Open commands are added to the file context menu, so a file is encrypted or decrypted in place without opening a separate vault window.
- **AES encryption:** Files and folders are encrypted with AES-256, one key per file wrapped by the account password; the encrypted file keeps its name plus the .axx extension.
- **Secured folders:** A folder can be marked as secured so its files stay encrypted at rest and open on demand for the applications you approve.
- **Key sharing:** Share keys grants another AxCrypt user access to a file without revealing the password, so encrypted attachments can be sent by mail or messenger.
- **Secure delete and shredding:** Secure Delete overwrites files and folders before removing them, and the recent-file list can be cleared the same way.
- **Cloud sync:** Works with Dropbox, Google Drive and OneDrive: encrypted files sync normally while the provider only ever stores ciphertext.
- **File versioning:** Older versions of changed files are kept in a local version store so an overwritten document can be recovered.
- **Multi-language interface:** The window and the context menu are translated into English, German, Spanish, French and Italian.

## How it works

1. Press the download button on this page and save the AxCrypt installer from the landing page, run the MSI and finish the sign-up screen.
2. In Explorer, right-click a file or folder, open the AxCrypt submenu and choose Secure; type the password when prompted.
3. The file is encrypted in place and appears in the Recent Files list of the AxCrypt window together with the date and algorithm.
4. To read it again, right-click and choose Open or Decrypt and enter the password, or add the folder to Secured Folders for on-demand opening.
5. Use Share keys to give another user access without sending the password, and Secure Delete or Clear Recent Files to wipe files from disk.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 7, 8, 10 or 11 | Windows 10 or 11 (64-bit) |
| Processor | x86 or x64 CPU | Dual-core or better |
| Memory (RAM) | 2 GB minimum | 4 GB or more |
| Disk Space | About 250 MB for the installed application | Room for encrypted backups and file versions |
| Privileges | Standard user account is enough; administrator for all-user install | Local administrator for the per-machine install |
| Network | Optional, for cloud sync, license activation and updates | Broadband connection |

## Compatibility

- Windows 7, 8, 10 and 11 in both 32-bit and 64-bit editions
- Windows Explorer context menu integration on the local and network drives
- Cloud sync folders from Dropbox, Google Drive, OneDrive and similar providers
- Companion apps for iOS and Android open the same .axx files
- Interface in English, German, Spanish, French and Italian

## FAQ

<details>
<summary>Is AxCrypt free?</summary>

There is a free tier for personal use and a paid Premium subscription; the installer on the vendor site is a trial that can be activated later. This repository is an independent reference page.

</details>

<details>
<summary>What algorithm does AxCrypt use?</summary>

AES-256, one key per file wrapped by your account password. The vendor states the key is derived from the password and never leaves the machine in plain form.

</details>

<details>
<summary>What happens if I forget the password?</summary>

There is no recovery without the password or a shared key. AxCrypt keeps an encrypted password vault but it opens with the same master password, so store it safely.

</details>

<details>
<summary>Can I encrypt files that are already in Dropbox or OneDrive?</summary>

Yes. Encrypt the file or add its folder as a Secured Folder; the provider syncs the .axx ciphertext and the plain data never reaches the cloud.

</details>

<details>
<summary>Does it work on 64-bit Windows 11?</summary>

Yes. Version 9.0.0.95 is published as an x64 MSI and runs on 32-bit and 64-bit Windows 7 through 11.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cc/download_axcrypt-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## License

Released under the Apache-2.0 License. Copyright (c) 2026 Petr Svoboda.
