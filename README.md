# Christ College WiFi Auto-Login (Windows)

Automatic background Wi-Fi sign-in utility for **Christ College of Engineering**. Once installed, it automatically logs you into campus Wi-Fi whenever your laptop connects.

---

## Download

- **[Download Latest Installer (`Install-CCE-WiFi.exe`)](https://github.com/AJVADkp/cce-wifi-autologin-releases/releases/latest/download/Install-CCE-WiFi.exe)**
- **[View All Releases](https://github.com/AJVADkp/cce-wifi-autologin-releases/releases)**

---

## Installation

1. Download **`Install-CCE-WiFi.exe`** from the link above.
2. Double-click **`Install-CCE-WiFi.exe`** and click **Yes** on the Windows Administrator prompt.
   > If Windows SmartScreen appears, click **More info** → **Run anyway**.
3. When **Configure Account** opens, enter your college Wi-Fi username and password, then save and exit.

That's it! The background service is installed and will automatically sign you in whenever you connect to campus Wi-Fi.

---

## Managing Your Setup (`CCE wifi config` on Desktop)

After installation, a **`CCE wifi config`** folder is placed on your Desktop:

- **Update Username or Password:** Run `Configure-Account.bat`
- **Add or Edit Wi-Fi Networks:** Run `Configure-WiFi.bat`
- **Test Your Connection:** Connect to campus WiFi and run `Test-Login.bat`
- **Uninstall:** Run `Uninstall.exe`

> **Note:** Do not rename, move, or delete the `CCE wifi config` folder or the files inside it.
