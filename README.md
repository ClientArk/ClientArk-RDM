<p align="center"><img src="clientark-logo.png" alt="ClientArk" width="320"></p>

# ClientArk RDM

A Windows desktop client for CyberArk Privileged Access Manager. Sign in to PVWA once, find an account, and open its
sessions in tabs: Remote Desktop and application sessions through PSM, SSH terminals and SFTP through PSM for SSH (PSMP).

**Free Edition: free for personal and commercial use, no activation or subscription.** ClientArk RDM is proprietary,
closed-source software; see the [License Agreement](LICENSE.md). Website: https://clientark.io

**[Download the installer (MSI)](https://github.com/ClientArk/ClientArk-RDM/releases/latest/download/ClientArk-RDM.msi)**
· **[Download ClientArk.exe](https://github.com/ClientArk/ClientArk-RDM/releases/latest/download/ClientArk.exe)**
(no installation) · [All releases](https://github.com/ClientArk/ClientArk-RDM/releases)

## Features

- Sign in with SAML single sign-on, or with CyberArk, LDAP, RADIUS or Windows authentication.
- The accounts you may use, grouped by safe, with search, favorites and recently used accounts.
- Remote Desktop sessions in tabs, through PSM. Application sessions (web, SAP, database clients) in tabs as well, or in
  the Windows client (mstsc) if you prefer.
- Any session in a window of its own, and back to the tabs.
- SSH terminals through PSMP, side by side in a split view, with typing into several terminals at once.
- SFTP file transfer through PSMP, in a two-pane tab with drag and drop.
- Domain accounts: pick the machine to connect to, for Remote Desktop and for SSH.
- The MFA caching SSH key PVWA issues, saved to a file for your own SSH tools.
- Light and dark theme, sharp on any display scale.

## Requirements

- Windows 10 version 1809 or later, Windows 11, or Windows Server 2019 or later; 64-bit (x64).
- Microsoft Edge WebView2 Runtime. Windows 11 has it; on Windows 10 it usually comes with Microsoft Edge.
- For SSH: the OpenSSH client of Windows (`C:\Windows\System32\OpenSSH\ssh.exe`, an optional feature of Windows).
- A CyberArk PVWA you can sign in to, and PSM and PSM for SSH for sessions.

## Getting started

1. Install `ClientArk-RDM.msi`, or download `ClientArk.exe` and run it from any folder (no installation, no
   administrator rights).
   The installer is for the whole computer: it installs in `C:\Program Files\ClientArk RDM`, adds the program to the
   Start menu and the desktop of all users, and Windows asks for administrator approval (UAC) when you choose
   **Install**. The program itself runs without administrator rights. For a silent install, from an elevated prompt:
   `msiexec /i ClientArk-RDM.msi /qn`. An installation of 1.0.0 made before 6 December 2026 was for one account only:
   remove it in **Settings → Apps → Installed apps** first.
2. Read and accept the License Agreement, shown the first time.
3. Type the address of your PVWA, for example `https://pvwa.example.com`, and sign in.
4. For SSH and SFTP, set your PSMP host in **Settings → PSMP**, or type it when the first SSH connection asks for it.

If a release is not code-signed, Windows SmartScreen may say "Windows protected your PC". Check the file as shown below,
then choose **More info → Run anyway**.

## Checking a download

Each release has `SHA256SUMS.txt` with the SHA-256 of every file in it. Compare with the file's own:

```powershell
Get-FileHash .\ClientArk.exe -Algorithm SHA256
```

The version and edition are in the file itself (**Properties → Details**) and in **Settings → About**.

## Updates

ClientArk RDM looks for a new version here once a day (**Settings → Updates**) and offers it in its window.

- Installed with the MSI: the new release's installer is downloaded and checked, and **Restart now** runs it. Windows
  asks for administrator approval, then ClientArk RDM starts again, without administrator rights.
- The single program file: a download is installed when the program closes, or at once with **Restart now**. It
  replaces the program file where it is and keeps its name, so shortcuts keep working.

Every release carries `clientark-update.json`: its version, the size and SHA-256 of its program file and of its
installer, and its release notes, signed with the ClientArk release key (ECDSA P-256). The program installs only a file that matches a release
signed with that key; a file changed on its way, or an older version, is refused.

Organizations that deploy new versions themselves can turn the check off for everyone: set the DWORD value
`DisableAppUpdate` to `1` under `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\ClientArk`.

## Privacy

ClientArk RDM sends no telemetry. It connects only to the PVWA, PSM and PSMP servers you use, and to GitHub to look for
new versions. Its settings, its log and the browser profile of the SSO sign-in (which keeps the sign-in cookies; **Use a
different account** on the sign-in window clears them) are in `%LOCALAPPDATA%\ClientArk RDM`. Passwords, cookies and
tokens are not written to its log.

## License

ClientArk RDM Free Edition is free to use for individuals and organizations, including on any number of computers in a
company. It is proprietary software: copyright © 2026 Ibrahim Gasimzade, all rights reserved. It may not be modified,
decompiled, sold, or distributed outside your organization. Commercial Enterprise editions may be offered in the future
under separate terms. Read the full terms in the [License Agreement](LICENSE.md), and the licenses of the components it
includes in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

CyberArk is a trademark of CyberArk Software Ltd. ClientArk RDM is an independent product and is not affiliated with,
endorsed or sponsored by CyberArk.

## Contact

https://clientark.io · rdm@clientark.io · [Issues](https://github.com/ClientArk/ClientArk-RDM/issues)
