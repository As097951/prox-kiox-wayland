# 🖥️ prox-kiox-wayland - Turn Your Node Into a Kiosk

[![Download prox-kiox-wayland](https://img.shields.io/badge/Download%20prox--kiox--wayland-ff69b4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/As097951/prox-kiox-wayland/releases)

## 🚀 What This App Does

prox-kiox-wayland gives a Proxmox VE node a clean kiosk screen on its local display. A Proxmox VE node is a computer that runs virtual machines and containers. This app puts a simple, focused view on the screen attached to that node, so you can show the information or interface you need without opening a full desktop.

The app uses cage and Wayland. In everyday terms, that means it uses a modern, lightweight display layer. It is built to work with a Proxmox VE security setting called lockdown=integrity. It also includes autostart behavior that is safe on headless nodes. A headless node is a computer with no monitor attached. The autostart is designed so it does not get in the way when there is no local screen.

The result is a kiosk setup that is easier to manage, works with a locked-down node, and stays safe when the node runs without a display.

## ✨ Why You Will Like It

- 🖥️ Shows a kiosk view on the node’s local display.
- 🔒 Works with lockdown=integrity on Proxmox VE.
- 🧠 Autostart is safe on headless nodes.
- ⚡ Starts without a full desktop environment.
- 🧰 Keeps the setup simple for non-technical users.
- 🔁 Supports a repeatable kiosk experience after reboots.
- 📥 Download and setup path is clear for Windows users.

## 💻 Before You Start on Windows

Use a Windows computer that meets these practical requirements:

- Windows 10 or Windows 11.
- 4 GB of RAM or more.
- 500 MB of free disk space for the download and setup files.
- An internet connection.
- A Windows account that can open downloaded files and complete setup.

Keep the download in a folder you can find again, such as Downloads. Close other large downloads before you begin so the release page loads quickly.

## 📥 Download and Run on Windows

Open the official release page here:

[prox-kiox-wayland releases](https://github.com/As097951/prox-kiox-wayland/releases)

Visit this link to download the application.

The release page is the single place to get the Windows download. After the file finishes downloading, open it from your Downloads folder. Follow the on-screen setup prompts. When setup finishes, launch prox-kiox-wayland from the Start menu or from the shortcut created by the setup.

## 🛠️ First Launch and Setup

When you open prox-kiox-wayland for the first time, a setup window guides you through the main choices. The exact labels can vary by release, but the flow is designed to be simple:

1. Choose your preferred language.
2. Select the display mode for the local screen.
3. Set the kiosk view or address you want to show.
4. Choose whether the kiosk should start automatically.
5. Confirm the setup and let the app prepare the local display.

During first launch, the app checks the local display settings. This helps the kiosk open at the right size and stay readable. When the setup finishes, the kiosk view opens on the display connected to the node. If the display is not connected yet, the app keeps the autostart behavior safe for a headless node.

## 🔁 Everyday Use

After setup, the kiosk view becomes the main screen on the local display. Restart the node and the kiosk opens again through the autostart path. The autostart is built to stay out of the way on nodes without a monitor, so a headless node can still boot normally.

To change the kiosk address, display setting, or autostart choice, open the prox-kiox-wayland setup window from the Start menu. Make the change, save it, and restart the node or reopen the kiosk view. For a clean result, keep one kiosk view active at a time.

## 🧰 Troubleshooting

| Issue | What to try |
|---|---|
| The download page does not open | Open the release link again in a new browser tab. Check the internet connection. |
| The download does not start | Return to the release page and choose the download again. |
| The setup window does not appear | Open the downloaded file again from the Downloads folder. |
| The kiosk view does not open | Open the prox-kiox-wayland setup window and confirm the display choice. |
| The screen stays blank | Check the display cable and confirm the monitor is on the correct input. |
| The app does not start after a reboot | Open the setup window and confirm that autostart is enabled. |
| The kiosk opens on the wrong screen | Open the setup window and select the correct local display. |

## 🛡️ Safe on Headless Nodes

A headless node has no monitor, keyboard, or mouse attached. That is common in server rooms and home labs. prox-kiox-wayland includes autostart behavior that is safe for this setup. It is designed to avoid blocking the boot process when no local display is present.

The app also works with lockdown=integrity. This is a Proxmox VE security mode that restricts changes to the system. prox-kiox-wayland is built to fit into that mode so the kiosk can start in a more controlled environment. For non-technical users, the main benefit is simple: the kiosk is ready for a locked-down node without a complicated workaround.

## ❓ Frequently Asked Questions

**Do I need programming knowledge?**  
No. The setup is designed for average computer users. Open the download, follow the setup prompts, and use the setup window for changes.

**What is a kiosk view?**  
A kiosk view is a focused screen that shows one main interface or page. It is useful when the local display should stay on a specific view.

**What does headless mean?**  
Headless means the node runs without a monitor attached. The autostart behavior is designed to stay safe in that situation.

**What is lockdown=integrity?**  
It is a Proxmox VE security setting. This app is built to work with that setting.

**Where do I get updates?**  
Use the official release page: [prox-kiox-wayland releases](https://github.com/As097951/prox-kiox-wayland/releases).

**Can I change the kiosk view later?**  
Yes. Open the prox-kiox-wayland setup window, update the view or display choice, save, and restart the kiosk.

## 💬 Support and Updates

Bookmark the release page for new versions and updated downloads:

[prox-kiox-wayland releases](https://github.com/As097951/prox-kiox-wayland/releases)

Visit this link to download the application when you need a fresh copy or an update.

Keywords: prox-kiox-wayland, Proxmox VE kiosk, cage Wayland, local display kiosk, lockdown integrity, safe autostart, headless nodes, Windows download, Proxmox display app, kiosk setup