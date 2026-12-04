**DISCLAIMER — USE AT YOUR OWN RISK**

> The procedures and files in this repository are provided for educational and informational purposes only. I tested them on my own JioFiber JCOW411 device, and they may not work—or may cause unexpected behavior, data loss, loss of access, device malfunction, or permanent damage—when used on other devices or firmware versions. You are solely responsible for deciding whether to use these instructions and for any consequences. Make your own backups, verify that you own or are authorized to modify the device, and proceed only if you understand the risks. I accept no responsibility or liability for damage, loss, or other issues arising from the use or misuse of this material. **By proceeding, you do so entirely at your own risk.**

# JioFiber JCOW411 — Persistent Root SSH Access

This repository documents the **Dropbear SSH server actually deployed and verified** on a JioFiber JCOW411 router running firmware 2.21. It focuses on the working configuration: the binary source, deployed file, startup script, firewall access, login verification, and reboot persistence.

The instructions and configuration below describe the recorded working setup. Values such as the LAN address and subnet are specific to the tested router and must be checked before reuse on another device.

## 1. Device and environment

| Item | Recorded value |
|---|---|
| Router | JioFiber JCOW411 |
| Firmware | `ARCNTF1_JCOW411_R2.21` (version 2.21) |
| Hardware revision | V01 |
| CPU architecture | ARMv7 |
| Linux kernel | 4.1.52 |
| SSH server | Dropbear multi-call, v2020.81 |
| Deployed executable | `/data/dropbearmulti` |
| Ed25519 host key | `/data/dropbear_ed25519_host_key` |
| Startup script | `/scripts/ssh.sh` |
| SSH port | TCP 22 |
| LAN bridge | `bdg2` |
| Tested router LAN address | `192.168.29.1` |
| Tested LAN subnet | `192.168.29.0/24` |

## 2. Original root-access reference

The earlier root-access research used this community repository:

- **JF-ROUTER:** https://github.com/Naitik1208/JF-ROUTER

## 3. Dropbear download source — exact package

The working Dropbear build was obtained from **BitFab's prebuilt static Dropbear builds**:

- **Download directory:** https://bitfab.org/dropbear-static-builds/
- **Exact v2020.81 ARM static archive listed in that directory:**  
  `dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz`
- **Direct archive URL:**  
  https://bitfab.org/dropbear-static-builds/dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz
- **Version:** Dropbear v2020.81
- **Build target:** ARM `arm-none-linux-gnueabi`
- **Build type:** statically linked
- **Upstream project:** https://github.com/mkj/dropbear

The BitFab directory listing identifies the archive above as the v2020.81 ARM static build. The historical local download record for this project names the saved archive `dropbear-arm-eabi.tgz` and records the extracted files `dropbearmulti` and `dropbearmulti.SHA256SUM`. The local filename is therefore recorded separately from the filename currently shown in BitFab's directory listing.

### Download and extraction

The direct download URL above is the package source. The following commands show an equivalent way to retrieve and unpack that archive on a Linux PC:

```sh
wget -O dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz \
  https://bitfab.org/dropbear-static-builds/dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz

tar -tzf dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz
mkdir -p dropbear-v2020.81
tar -xzf dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz \
  -C dropbear-v2020.81
```

The project record confirms that the downloaded archive was saved locally as `dropbear-arm-eabi.tgz` and contained `dropbearmulti` plus `dropbearmulti.SHA256SUM`. The exact historical download command and the exact PC-to-router binary transfer command were not retained, so they are not presented as commands that were definitely used at the time.

### Binary deployed on the router

The extracted multi-call executable was placed in persistent storage at:

```text
/data/dropbearmulti
```

Recorded SHA-256 of the **deployed router binary**:

```text
6e76f91ad0ee28757e3f220335a6ba48e270b9062adaf0084e4f3ab59c2ce916
```

This checksum identifies the deployed `/data/dropbearmulti` file. It is not the checksum of the compressed `.tgz` archive. The archive checksum was not preserved in the project record.

## 4. What was configured

The working setup consisted of these changes:

1. Placed the Dropbear multi-call executable at `/data/dropbearmulti`.
2. Stored an Ed25519 host key at `/data/dropbear_ed25519_host_key`.
3. Added a LAN-only TCP port 22 allow rule to the `fwInBypass` firewall chain.
4. Created `/scripts/ssh.sh` to add the firewall rule if missing and start Dropbear if it was not already running.
5. Made `/scripts/ssh.sh` executable.
6. Relied on a custom `/etc/init.d/rcS` startup-runner block that had already been added during the earlier permanent-Telnet-access work. That block executes executable `*.sh` files from `/scripts` at boot. The SSH setup reused this pre-existing change; it did not add the runner as a new SSH-specific change.
7. Successfully logged in over SSH as root and verified the root identity.
8. Rebooted the router and successfully reconnected over SSH.
9. Confirmed that the existing Telnet recovery access also continued to work after reboot.
10. Added a distinct shell prompt for SSH and Telnet sessions in `/etc/profile`.

## 5. Persistent startup script

The deployed `/scripts/ssh.sh` content was:

```sh
#!/bin/sh

IPT="/pfrm2.0/bin/iptables"
DROPBEAR="/data/dropbearmulti"
KEY="/data/dropbear_ed25519_host_key"
PIDFILE="/data/dropbear.pid"
LOG="/data/dropbear-start.log"

if ! $IPT -C fwInBypass -s 192.168.29.0/24 -i bdg2 -p tcp --dport 22 -j ACCEPT 2>/dev/null; then
    $IPT -I fwInBypass 3 -s 192.168.29.0/24 -i bdg2 -p tcp --dport 22 -j ACCEPT
fi

if ! ps w | grep '[d]ropbearmulti dropbear' >/dev/null 2>&1; then
    $DROPBEAR dropbear -r "$KEY" -p 192.168.29.1:22 -P "$PIDFILE" >> "$LOG" 2>&1
fi
```

The script was made executable with:

```sh
chmod 755 /scripts/ssh.sh
```

The `/scripts/ssh.sh` file does not make itself persistent. It runs at boot because `/etc/init.d/rcS` had already been edited during the earlier work to make Telnet access persistent. That earlier edit added a custom runner which scans `/scripts/*.sh` and executes each executable script in the background. The SSH setup reused that mechanism. Therefore, the documented SSH persistence depends on this pre-existing `rcS` modification and on the `/scripts` runner being present and active. A stock/unmodified firmware image should not be assumed to contain this runner.

### How the multi-call binary is invoked

The startup script does not call a separate `dropbear` executable. It invokes the `dropbear` applet inside the multi-call binary:

```sh
/data/dropbearmulti dropbear -r /data/dropbear_ed25519_host_key \
  -p 192.168.29.1:22 -P /data/dropbear.pid
```

The server uses the Ed25519 host key, listens on the router's tested LAN address at TCP port 22, and writes its PID file under `/data`.

## 6. Firewall rule

The rule used for LAN SSH access was:

```sh
iptables -I fwInBypass 3 -i bdg2 -s 192.168.29.0/24 -p tcp --dport 22 -j ACCEPT
```

The startup script checks whether the equivalent rule already exists before inserting it.

The interface, subnet, and address are the values from the working router configuration:

- Bridge: `bdg2`
- LAN subnet: `192.168.29.0/24`
- Router address: `192.168.29.1`

Do not copy these values blindly to a router with a different LAN configuration.

## 7. SSH login

From a PC connected to the router's LAN:

```sh
ssh root@192.168.29.1
```

## 8. Successful verification

Inside the SSH session, the following commands were used:

```sh
id
echo "$SSH_CONNECTION"
```

The recorded successful checks were:

- Root SSH login succeeded.
- `id` confirmed UID `0`.
- `SSH_CONNECTION` was present in the SSH session.
- SSH remained available after a router reboot.
- The pre-existing Telnet recovery access also remained available after reboot.

The reboot test is important: it confirmed that the SSH startup arrangement persisted through the pre-existing `/etc/init.d/rcS` custom runner, and that the existing Telnet recovery path had not been broken.

## 9. Useful checks for the deployed setup

Run these from the router shell:

```sh
# Dropbear process
ps w | grep '[d]ropbearmulti'

# Firewall rule
iptables -L fwInBypass -n --line-numbers

# Startup script and deployed binary
ls -l /scripts/ssh.sh /data/dropbearmulti

# Startup log
cat /data/dropbear-start.log
```

From the LAN PC:

```sh
ssh root@192.168.29.1
```

Inside the SSH session:

```sh
id
echo "$SSH_CONNECTION"
```

These are checks for the documented implementation, not a claim that every possible diagnostic or alternative setup was tested.

## 10. Boot persistence prerequisite: earlier permanent-Telnet modification

The SSH startup arrangement has an important prerequisite that must not be omitted when reproducing this setup: **permanent Telnet access and its startup-runner modification were established first**. During that earlier work, `/etc/init.d/rcS` was edited to run executable shell scripts stored in `/scripts`. The later SSH work simply placed `/scripts/ssh.sh` in that directory and made it executable.

The relevant runner block in the supplied, edited `rcS` file is:

```sh
for i in /scripts/*.sh; do
    if [ -x "$i" ]; then
        echo "Executing custom script: $i"
        "$i" &
    fi
done
```

This loop runs at boot. It checks each `/scripts/*.sh` file for its executable bit and launches it in the background. Consequently:

- The `/etc/init.d/rcS` edit predates the SSH installation; it was made for the earlier permanent-Telnet setup.
- `/scripts/ssh.sh` is picked up by that runner because it is executable (`chmod 755`).
- The SSH setup is **not a standalone, stock-firmware procedure**. It depends on the previously established persistent-Telnet/startup-runner foundation.
- On a router without that `rcS` runner, placing `/scripts/ssh.sh` in `/scripts` alone will not make SSH start automatically after reboot.
- Do not replace or remove the existing runner casually: it is part of the router's established Telnet recovery and SSH boot arrangement.

The complete `rcS` file contains other vendor boot logic and historical edits. This repository records the relevant runner block and its dependency; it is not a replacement `rcS` file. Preserve a device-specific backup before any future boot-script changes.

## 11. Components deliberately left unchanged

The following were not modified as part of this SSH implementation:

- `/scripts/service.sh`
- The existing Telnet startup and recovery mechanism
- The Telnet watchdog
- Vendor TR-069/ACS scripts or configuration
- Firmware update scripts
- Firmware images or firmware partitions
- NAND, MTD, or UBI contents used by the firmware

No firmware replacement or flash operation was part of this SSH setup.

## 12. Security notes

- The firewall rule is limited to the configured LAN subnet and `bdg2` interface.
- Do not expose TCP port 22 to the public Internet.
- `/data/dropbear_ed25519_host_key` is a private host key. Do not publish it.
- Do not commit root passwords, password hashes, ACS credentials, serial identifiers, router configuration dumps, full flash backups, or private PC keys.
- The existing Telnet recovery path was deliberately preserved.
- Review `git status` and staged changes before publishing this repository.

See [SECURITY.md](SECURITY.md) and [docs/SECURITY-NOTES.md](docs/SECURITY-NOTES.md) for the repository's security notes.

## 13. Repository layout

```text
.
├── README.md
├── SECURITY.md
├── .gitignore
└── docs/
    ├── IMPLEMENTATION.md
    ├── COMMAND-REFERENCE.md
    └── SECURITY-NOTES.md
```
