# Installation

## Desktop app (Windows 10 / 11)

1. Open the [latest release](https://github.com/furk8n/LabLaby/releases/latest).
2. Download **`LabLaby-Setup-<version>.exe`** and run it. It installs for your user only and does not need administrator rights.
   - Prefer not to install? Download **`LabLaby-<version>-Windows-tasinabilir.zip`**, extract it anywhere and run `LabLaby.exe` (portable version).
3. Windows may show **"Windows protected your PC"** because the app is not code-signed. Click **More info → Run anyway**.
4. On first start a welcome screen explains the basics. A `LabLaby` folder is created on your desktop.

The app keeps running in the system tray (next to the clock) when you close its window, so downloads are always caught. To quit completely: tray icon → **Quit** (*Çıkış*). It also starts with Windows; you can turn this off in **Settings** (*Ayarlar*).

### Updates

- **Installer version:** updates download automatically. When one is ready, an orange notice appears in the bottom-right corner of every screen: click **Restart and install** (*Yeniden başlat ve kur*). You can also check manually: **Settings → Updates → Check for updates** (*Ayarlar → Güncellemeler → Güncellemeleri denetle*).
- **Portable version:** you are notified of new versions; download the new zip from Releases.
- Skipping updates is not recommended. The extension and the desktop app talk to each other, and an old version may stop working properly with a newer one.

## Chrome extension

- **From the Chrome Web Store:** search for **LabLaby**, or use the link in the desktop app's settings, and click **Add to Chrome**. Chrome updates it automatically.
- **Manually (developer mode):** download `LabLaby-Eklenti-<version>.zip` from Releases and extract it. In Chrome open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the extracted folder.

The extension also works in other Chromium browsers (Edge, Brave, Opera). It works without the desktop app.

## Connecting the two

Nothing to configure: when both are running, they find each other automatically on your computer (`127.0.0.1:47615`). The connection never leaves your computer.

- Desktop: the sidebar shows the connection status.
- Extension: the reading list shows a **LabLaby** box with the connection status, the desktop version and the last sync.

If one side is too old for the other, both show an "update" warning.
