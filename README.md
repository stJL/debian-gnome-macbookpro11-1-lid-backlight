# Debian GNOME MacBookPro11,1 Lid Backlight Control

**English** | [繁體中文](README.zh-TW.md)

A lid-backlight control solution for the **2013 13-inch Retina MacBook Pro (MacBookPro11,1)** running **Debian 13 with GNOME**.

This project automatically turns off the internal display backlight when the laptop lid is closed, restores the previous brightness when opened, and allows the system to remain running for remote access.

The goal is to make an older MacBook practical as a headless or closed-lid Linux machine without unnecessarily suspending the system.

## Features

- Automatically turn off the internal display backlight after the lid has remained closed for **1 second**.
- Restore the previously saved brightness when the lid is opened.
- Re-check the ACPI lid state before changing the backlight.
- Use a short delay when opening the lid to reduce unwanted changes caused by transient lid-state events.
- Keep Linux running with the appropriate `systemd-logind` configuration.
- Record diagnostic messages for troubleshooting.
- Automatically check the lid state on boot so closed-lid reboots also turn off the backlight.
- Support running both GNOME Remote Desktop modes side by side on separate ports (**3389** for Remote Login and **3390** for Desktop Sharing).

## Tested Environment

| Component | Configuration |
|---|---|
| Laptop | 2013 13-inch Retina MacBook Pro |
| Model identifier | MacBookPro11,1 |
| Operating system | Debian 13 (Trixie) |
| Desktop environment | GNOME |
| Backlight interface | `/sys/class/backlight/acpi_video0` |
| Lid state interface | `/proc/acpi/button/lid/*/state` |
| Event handler | ACPID |
| Remote access | GNOME Remote Desktop (RDP on ports 3389 & 3390) |

This project was developed and tested on the hardware and software listed above.

Other MacBook models or Linux distributions may work if they expose compatible ACPI lid-state and backlight interfaces, but they have not been verified.

## How It Works

The solution uses ACPID to detect lid events and a shell script to control the internal display backlight.

### When the lid is closed

1. Read and save the current brightness level.
2. Wait for 1 second.
3. Check the lid state again.
4. If the lid is still closed, set the backlight brightness to `0`.

### When the lid is opened

1. Wait for 0.3 seconds.
2. Check the lid state again.
3. Restore the previously saved brightness.
4. Remove the temporary brightness record.

The delays and state checks help avoid unnecessary backlight changes during lid movement.

The saved brightness is stored temporarily at:

```text
/run/lid-backlight-brightness
```

This file is automatically cleared when the system reboots.

## Requirements

- Debian 13 (Trixie) with GNOME (the tested configuration).
- `acpid`.
- A working ACPI lid-state interface.
- A writable Linux backlight interface.
- Root privileges for installation and configuration.

## Installation

### 1. Install ACPID

```bash
sudo apt update
sudo apt install acpid
sudo systemctl enable --now acpid
```

### 2. Check the backlight interface

List the available backlight devices:

```bash
ls -l /sys/class/backlight/
```

The tested MacBook exposes:

```text
/sys/class/backlight/acpi_video0
```

Check the current and maximum brightness:

```bash
cat /sys/class/backlight/acpi_video0/brightness
cat /sys/class/backlight/acpi_video0/max_brightness
```

If your system exposes a different backlight device, edit the `BACKLIGHT` variable in `lid-backlight.sh`.

### 3. Check the ACPI lid-state interface

```bash
cat /proc/acpi/button/lid/*/state
```

The output should indicate either:

```text
state: open
```

or:

```text
state: closed
```

### 4. Install the script

Clone this repository:

```bash
git clone [https://github.com/stJL/debian-gnome-macbookpro11-1-lid-backlight.git](https://github.com/stJL/debian-gnome-macbookpro11-1-lid-backlight.git)
cd debian-gnome-macbookpro11-1-lid-backlight
```

Install the script:

```bash
sudo install -m 755 lid-backlight.sh /etc/acpi/lid-backlight.sh
```

Install the ACPID event rule:

```bash
sudo install -m 644 lid-backlight.acpi /etc/acpi/events/lid-backlight
```

Restart ACPID:

```bash
sudo systemctl restart acpid
```

### 5. Install the boot-time lid check service (Recommended)

Since `acpid` only reacts to lid state changes (edge-triggered), rebooting the laptop while the lid is already closed will leave the backlight on. Install this systemd service to check the lid state once on boot:

```bash
sudo install -m 644 lid-backlight-boot.service /etc/systemd/system/lid-backlight-boot.service
sudo systemctl daemon-reload
sudo systemctl enable lid-backlight-boot.service
```

### 6. Configure systemd-logind to ignore lid closure

To prevent the system from suspending when the lid is closed, create:

`/etc/systemd/logind.conf.d/ignore-lid.conf`

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
LidSwitchIgnoreInhibited=yes
```

Reboot to apply the configuration:

```bash
sudo reboot
```

**Important:** This configuration prevents systemd-logind from suspending the system due to lid closure. It does not turn off the display backlight by itself. The ACPID script handles that separately.

### 7. Prevent Mutter from Disabling Remote Desktop When the Lid Is Closed (UPower)

Even when `systemd-logind` is configured to ignore lid closure, UPower may still report the closed-lid state to GNOME Mutter.

Mutter may then refuse to activate the built-in display panel, producing an error similar to:

```text
Refusing to activate a closed laptop panel
```

This can cause user-level Desktop Sharing (RDP `3390`) to disconnect or become unavailable when the lid is closed, even though the RDP service is still listening.

On the MacBookPro11,1 tested in this project, setting UPower to ignore lid events resolved this issue while keeping the UPower service running.

**1. Back up the original configuration**

```bash
sudo cp -a /etc/UPower/UPower.conf /etc/UPower/UPower.conf.before-ignorelid
```

**2. Edit the UPower configuration**

```bash
sudoedit /etc/UPower/UPower.conf
```

Under the `[UPower]` section, set:

```ini
IgnoreLid=true
```

**3. Restart UPower**

```bash
sudo systemctl unmask --runtime upower.service
sudo systemctl restart upower.service
systemctl is-active upower.service
```

Confirm that the service reports `active`.

**4. Log out and back into GNOME**

Log out of the current GNOME session and log back in so Mutter picks up the updated lid state.

Then close the lid and test whether RDP `3390` can still connect to and control the desktop.

**Important notes:**

- `IgnoreLid=true` tells UPower to ignore lid events; it does not disable the UPower service.
- The existing ACPID lid event handler and backlight control script continue to work.
- Keep the existing `systemd-logind` lid-ignore configuration.
- This solution has been successfully tested on the project's MacBookPro11,1 running Debian 13 and GNOME 48.

**Reverting the configuration**

To restore the original behavior, change `IgnoreLid=true` back to `IgnoreLid=false`, or restore the backup. Restart UPower and log out and back into GNOME afterward.

## Testing

After installation:

1. Open the lid and note the current brightness level.
2. Close the lid.
3. Wait approximately 3–5 seconds.
4. Confirm that the internal display backlight is off.
5. Connect to the machine using SSH or your configured remote desktop service.
6. Open the lid and confirm that the previous brightness is restored.

Try closing the lid at different speeds and repeat the test several times.

## Troubleshooting

### Check the lid state

```bash
cat /proc/acpi/button/lid/*/state
```

### Check the current brightness

```bash
cat /sys/class/backlight/acpi_video0/brightness
```

### Monitor ACPI events

```bash
sudo acpi_listen
```

### View the diagnostic log

The script writes diagnostic messages to:

```text
/run/lid-backlight-debug.log
```

View the log:

```bash
sudo cat /run/lid-backlight-debug.log
```

The log is stored in `/run`, so it will not persist across reboots.

## Uninstallation

Remove the boot check service, ACPID event rule, and script:

```bash
sudo systemctl disable --now lid-backlight-boot.service
sudo rm -f /etc/systemd/system/lid-backlight-boot.service
sudo systemctl daemon-reload
sudo rm -f /etc/acpi/events/lid-backlight
sudo rm -f /etc/acpi/lid-backlight.sh
sudo systemctl restart acpid
```

If you also want to restore the default lid-suspend behavior, remove the logind override:

```bash
sudo rm -f /etc/systemd/logind.conf.d/ignore-lid.conf
sudo reboot
```
## Optional: Running GNOME Remote Desktop in Dual Mode (3389 & 3390)

GNOME Remote Desktop on Debian 13 can run both modes concurrently on separate ports instead of treating them as mutually exclusive:

- **Port `3389` (Remote Login — System-level):** Connects through GDM and starts a separate session. Works even when the user is not logged in locally or after a reboot with the lid closed.
- **Port `3390` (Desktop Sharing — User-level):** Controls the currently logged-in GNOME desktop session directly. Disconnecting the RDP client does not terminate the local session.

### Keyring, Automatic Login, and Certificate Notes

- **Coexistence vs. Keyring/Login behavior:** Having both `3389` and `3390` enabled is supported; do not treat GNOME Keyring or login-state quirks as an inability for the two modes to coexist.
- **GNOME Keyring & Automatic Login:** User-level Desktop Sharing (`3390`) relies on the user's GNOME Keyring to store and unlock credentials/settings. If Automatic Login is enabled and the keyring has not been unlocked yet, user-level session access or stored secrets may require unlocking or manual sign-in. Disabling Automatic Login or unlocking the keyring avoids those prompts when using `3390`.
- **Certificates & Credentials:** System-level Remote Login (`3389`) uses system-managed TLS certificates and credentials under `gnome-remote-desktop` (`grdctl --system`), whereas user-level Desktop Sharing (`3390`) uses the user's session configuration and keyring. Keep their credentials and certificates separate as configured below.

### 1. Keep or Configure System-Level Remote Login (Port 3389)

If you already have port `3389` working, keep your existing configuration intact. To set it up from scratch, generate a self-signed TLS certificate owned by `gnome-remote-desktop`:

```bash
sudo mkdir -p /var/lib/gnome-remote-desktop/.local/share/gnome-remote-desktop
sudo openssl req -new -newkey rsa:4096 -days 3650 -nodes -x509 \
  -subj "/C=TW/ST=None/L=None/O=GNOME/CN=debian" \
  -keyout /var/lib/gnome-remote-desktop/.local/share/gnome-remote-desktop/rdp-tls.key \
  -out /var/lib/gnome-remote-desktop/.local/share/gnome-remote-desktop/rdp-tls.crt
sudo chown -R gnome-remote-desktop:gnome-remote-desktop /var/lib/gnome-remote-desktop/.local
```

Configure TLS paths, credentials (replace `<username>` and `<password>`), and enable the system-level service:

```bash
sudo grdctl --system rdp set-tls-cert /var/lib/gnome-remote-desktop/.local/share/gnome-remote-desktop/rdp-tls.crt
sudo grdctl --system rdp set-tls-key /var/lib/gnome-remote-desktop/.local/share/gnome-remote-desktop/rdp-tls.key
sudo grdctl --system rdp set-credentials "<username>" "<password>"
sudo grdctl --system rdp enable
sudo systemctl enable --now gnome-remote-desktop.service
```

### 2. Enable and Use User-Level Desktop Sharing (Port 3390)

With port `3389` used by system-level Remote Login, configure user-level Desktop Sharing on port `3390` so you can interact with the active GNOME session directly:

1. Ensure the user is logged into the GNOME desktop session (and the GNOME Keyring is unlocked).
2. Enable RDP in the user-level `grdctl` configuration, set the port to `3390`, and configure credentials if prompted:

```bash
grdctl rdp set-port 3390
grdctl rdp enable
systemctl --user enable --now gnome-remote-desktop.service
```

*(You can also enable and configure **Desktop Sharing** via GNOME **Settings** > **System** > **Remote Desktop** while logged into the session, and verify/adjust port `3390` via `grdctl rdp` if needed.)*

### 3. Connect and Verify Both Modes

- Connect to `<host>:3389` to log in via GDM and open a session.
- Connect to `<host>:3390` to view and control the already logged-in GNOME session; closing or disconnecting the RDP client leaves the local session running.

## Limitations and Notes

- This project was tested on a MacBookPro11,1 running Debian 13 with GNOME.
- Backlight device names may differ between MacBook models.
- The ACPI lid-state interface may also differ between systems.
- The 1-second closing delay and 0.3-second opening delay are based on testing on the hardware listed above.
- This project does not install or configure SSH, RDP, networking, or remote access services.
- Keeping a laptop running with its lid closed may increase internal temperatures. Ensure adequate ventilation.

## Acknowledgements

This project was implemented and tested by the repository maintainer on their own hardware.

**ChatGPT by OpenAI** assisted with technical troubleshooting, shell-script development, debugging, documentation, and project organization throughout the process.

The final implementation and hardware testing were carried out by the repository maintainer, with AI assistance.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
