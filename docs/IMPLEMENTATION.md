# Implementation record

## 1. Device baseline

Work was performed on a JioFiber JCOW411, firmware baseline `ARCNTF1_JCOW411_R2.21` (2.21), hardware revision V01. Recorded platform details: ARMv7, Linux 4.1.52, Broadcom BCM6878-family (exact SoC marking should be independently confirmed).

A working root Telnet shell already existed and was retained as the recovery channel.

## 2. Dropbear binary

A static ARM Dropbear multi-call binary v2020.81 was placed at `/data/dropbearmulti`, executable mode `755`.

Recorded SHA-256:

```text
6e76f91ad0ee28757e3f220335a6ba48e270b9062adaf0084e4f3ab59c2ce916
```

This is the hash of the binary used in this setup, not a claim that it is an official vendor package.

## 3. Host key

An Ed25519 host key was stored at `/data/dropbear_ed25519_host_key`. The private key must remain on the router and must never be committed to GitHub.

## 4. Firewall

The rule inserted into the existing `fwInBypass` chain was:

```sh
iptables -I fwInBypass 3 -i bdg2 -s 192.168.29.0/24 -p tcp --dport 22 -j ACCEPT
```

It allows SSH only from the LAN subnet when traffic arrives through `bdg2`.

## 5. Persistent startup script

The executable `/scripts/ssh.sh` contained:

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

The existing `/etc/init.d/rcS` boot script runner already ran executable scripts in `/scripts`, so it was not modified. The script restores the LAN firewall rule if absent and starts Dropbear if the process is not detected.

## 6. Login verification

From the LAN, the PC connected using:

```sh
ssh root@192.168.29.1
```

Root identity was verified (`Uid: 0 0 0 0`) and `SSH_CONNECTION` was present. Root password authentication worked. Do not publish the actual password or password hash.

Non-fatal messages observed included an SSH key-exchange compatibility warning and `wtmp_write: problem writing /dev/null/wtmp: Not a directory`; neither prevented login.

## 7. SSH/Telnet prompt distinction

A backup of `/etc/profile` was made. The following block was appended:

```sh
# Set a distinct prompt for SSH and Telnet sessions
if [ -n "$SSH_CONNECTION" ]; then
    PS1='SSH> '
else
    PS1='TELNET> '
fi
export PS1
```

New SSH sessions showed `SSH>` and Telnet sessions showed `TELNET>`.

## 8. Reboot test

After reboot, the user reported that both root SSH and the existing Telnet access connected successfully. This verifies persistence on this device/configuration only.

## 9. File transfer

SCP/SFTP were not enabled. The expected SFTP server path and `scp` command were absent. A simple text transfer using an SSH session and `cat` was tested and its checksum matched. Do not assume general-purpose SFTP/SCP is available.

## 10. Left untouched

- `/scripts/service.sh` and the Telnet watchdog/recovery mechanism
- Vendor FTP startup files
- TR-069/ACS startup and keepalive scripts
- Firmware flashing and post-upgrade scripts
- NAND, MTD and UBI partitions
