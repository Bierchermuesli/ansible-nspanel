# NSPanel Pro - Ansible Update Playbook

Ansible playbook to update and debloat [Sonoff NSPanel Pro](https://sonoff.tech/product/central-control-panel/nspanel-pro/) devices over ADB. Supports multiple panels in one run.

**What it does:**

- Fetches the latest [NSPanel Pro Tools](https://github.com/seaky/nspanel_pro_tools_apk) APK from GitHub releases
- Fetches the latest [Home Assistant Companion](https://github.com/home-assistant/android) (minimal) APK
- Downloads APKs once, installs to all panels in parallel
- Removes known bloatware packages via `pm uninstall --user 0`

---

## Requirements

- Ansible >= 2.12
- `adb` installed on the controller (`apt install adb` / `brew install android-platform-tools`)
- ADB enabled on each NSPanel Pro (Settings → Developer options → USB debugging, then `adb connect <ip>:5555`)
- NSPanel Pro must already be rooted / have developer mode unlocked — see [sources](#sources)

---

## Setup

**1. Clone / copy this folder**

```bash
git clone https://github.com/your-user/nspanel-pro-ansible
cd nspanel-pro-ansible
```

**2. Create your inventory**

Copy the example and fill in your device IPs:

```bash
cp inventory.yaml.example inventory.yaml
```

```yaml
# inventory.yaml
all:
  children:
    nspanels:
      vars:
        adb_port: 5555
      hosts:
        nspanel-living-room:
          adb_host: 192.168.1.100
        nspanel-bedroom:
          adb_host: 192.168.1.101
```

**3. Verify ADB connectivity**

```bash
adb connect 192.168.1.100:5555
adb devices -l
```

---

## Usage

**Update all panels (latest release):**

```bash
ansible-playbook -i inventory.yaml nspanel-update.yaml
```

**Update a single panel:**

```bash
ansible-playbook -i inventory.yaml nspanel-update.yaml --limit nspanel-living-room
```

**Pin to a specific NSPanel Pro Tools version:**

```bash
ansible-playbook -i inventory.yaml nspanel-update.yaml -e "nspanel_tools_version=v2.3.3"
```

**Dry-run (check mode) — shows what would change without touching devices:**

```bash
ansible-playbook -i inventory.yaml nspanel-update.yaml --check
```

---

## Packages removed (debloat)

The following packages are removed with `pm uninstall --user 0` (non-destructive — can be restored with a factory reset). Source: [CFenner/NSPanelPro-Config](https://github.com/CFenner/NSPanelPro-Config).

| Package | Description |
|---|---|
| `com.rockchip.devicetest` | Device testing utility |
| `com.android.gl2jni` | OpenGL test app |
| `com.eWeLinkNSPro.dev` | eWeLink development build |
| `com.smatek.test` | Generic test app |
| `acr.browser.barebones` | Bare-bones browser |
| `com.android.music` | Stock music player |
| `com.DeviceTest` | General device test tool |
| `com.cghs.stresstest` | Stress test app |

---

## Example output

<details>
<summary>Full playbook run — 2 panels, click to expand</summary>

```
ansible-playbook nspanel-pro/nspanel-update.yaml 


PLAY [Update NSPanel Pro devices] ******************************************************************

TASK [Create APK download directory] ***************************************************************
ok: [nspanel1.home.example.com -> localhost]

TASK [Fetch NSPanel Pro Tools release info] ********************************************************
ok: [nspanel1.home.example.com -> localhost]

TASK [Find NSPanel Pro Tools APK asset] ************************************************************
ok: [nspanel1.home.example.com -> localhost]

TASK [Fetch HA Android release info] ***************************************************************
ok: [nspanel1.home.example.com -> localhost]

TASK [Find HA Companion minimal APK asset] *********************************************************
ok: [nspanel1.home.example.com -> localhost]

TASK [Show versions to be installed] ***************************************************************
ok: [nspanel1.home.example.com -> localhost] => {
    "msg": [
        "NSPanel Pro Tools: v2.3.4Beta3 — nspanel-pro-tools-2.3.4-beta3-release.apk",
        "HA Companion:      2026.3.2 — app-minimal-release.apk",
        "WebView:           not in release, skipping"
    ]
}

TASK [Download NSPanel Pro Tools APK] **************************************************************
ok: [nspanel1.home.example.com -> localhost]

TASK [Download WebView APK] ************************************************************************
skipping: [nspanel1.home.example.com]

TASK [Download HA Companion APK] *******************************************************************
ok: [nspanel1.home.example.com -> localhost]

TASK [Include ADB install tasks] *******************************************************************
included: /home/sgr/nc/projects/ansible/nspanel-pro/tasks/nspanel_adb_install.yaml for nspanel1.home.example.com, nspanel2.home.example.com

TASK [Connect via ADB] *****************************************************************************
reference_appendices/interpreter_discovery.html for more information.
changed: [nspanel2.home.example.com]
changed: [nspanel1.home.example.com]

TASK [Wait for device to be ready] *****************************************************************
changed: [nspanel2.home.example.com]
changed: [nspanel1.home.example.com]

TASK [Install WebView APK] *************************************************************************
skipping: [nspanel1.home.example.com]
skipping: [nspanel2.home.example.com]

TASK [Install NSPanel Pro Tools APK] ***************************************************************
changed: [nspanel1.home.example.com]
changed: [nspanel2.home.example.com]

TASK [Install HA Companion APK] ********************************************************************
ok: [nspanel1.home.example.com]
changed: [nspanel2.home.example.com]

TASK [Install results] *****************************************************************************
ok: [nspanel1.home.example.com] => {
    "msg": [
        "WebView: skipped",
        "Tools:   Performing Streamed Install\nSuccess",
        "HA:      Performing Streamed Install"
    ]
}
ok: [nspanel2.home.example.com] => {
    "msg": [
        "WebView: skipped",
        "Tools:   Performing Streamed Install\nSuccess",
        "HA:      Performing Streamed Install\nSuccess"
    ]
}

TASK [Remove bloatware packages] *******************************************************************
ok: [nspanel2.home.example.com] => (item=com.rockchip.devicetest)
ok: [nspanel1.home.example.com] => (item=com.rockchip.devicetest)
ok: [nspanel2.home.example.com] => (item=com.android.gl2jni)
ok: [nspanel1.home.example.com] => (item=com.android.gl2jni)
ok: [nspanel2.home.example.com] => (item=com.eWeLinkNSPro.dev)
ok: [nspanel1.home.example.com] => (item=com.eWeLinkNSPro.dev)
ok: [nspanel2.home.example.com] => (item=com.smatek.test)
ok: [nspanel1.home.example.com] => (item=com.smatek.test)
ok: [nspanel2.home.example.com] => (item=acr.browser.barebones)
ok: [nspanel1.home.example.com] => (item=acr.browser.barebones)
ok: [nspanel2.home.example.com] => (item=com.android.music)
ok: [nspanel1.home.example.com] => (item=com.android.music)
ok: [nspanel2.home.example.com] => (item=com.DeviceTest)
ok: [nspanel1.home.example.com] => (item=com.DeviceTest)
ok: [nspanel2.home.example.com] => (item=com.cghs.stresstest)
ok: [nspanel1.home.example.com] => (item=com.cghs.stresstest)

TASK [Disconnect ADB] ******************************************************************************
ok: [nspanel1.home.example.com]
ok: [nspanel2.home.example.com]

PLAY RECAP *****************************************************************************************
nspanel1.home.example.com : ok=16   changed=3    unreachable=0    failed=0    skipped=2    rescued=0    ignored=0   
nspanel2.home.example.com : ok=8    changed=4    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0   

```

</details>

---

## Sources

- [seaky/nspanel_pro_tools_apk](https://github.com/seaky/nspanel_pro_tools_apk) — NSPanel Pro Tools APK, releases and documentation
- [CFenner/NSPanelPro-Config](https://github.com/CFenner/NSPanelPro-Config) — debloat package list
- [home-assistant/android](https://github.com/home-assistant/android) — Home Assistant Companion app
- [blakadder.com — NSPanel Pro sideload guide](https://blakadder.com/nspanel-pro-sideload/) — initial ADB setup and rooting
- [DeepWiki installation guide](https://deepwiki.com/seaky/nspanel_pro_tools_apk/2-installation-and-setup) — installation overview
