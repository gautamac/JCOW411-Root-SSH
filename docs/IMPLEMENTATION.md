# Implemented Configuration

This document records the SSH configuration deployed and verified on the JioFiber JCOW411. It describes the working implementation only.

## Device and software

| Item | Recorded value |
|---|---|
| Router | JioFiber JCOW411 |
| Firmware | `ARCNTF1_JCOW411_R2.21` (2.21) |
| Hardware revision | V01 |
| CPU architecture | ARMv7 |
| Linux kernel | 4.1.52 |
| Dropbear | v2020.81 static ARM multi-call |
| Deployed binary | `/data/dropbearmulti` |
| Binary SHA-256 | `6e76f91ad0ee28757e3f220335a6ba48e270b9062adaf0084e4f3ab59c2ce916` |

## Dropbear download source

The working Dropbear build came from BitFab's prebuilt static builds:

- Download directory: https://bitfab.org/dropbear-static-builds/
- v2020.81 ARM static archive: `dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz`
- Direct archive URL: https://bitfab.org/dropbear-static-builds/dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz
- Build target: `arm-none-linux-gnueabi`
- Build type: statically linked
- Upstream Dropbear project: https://github.com/mkj/dropbear

The historical local download record names the saved archive `dropbear-arm-eabi.tgz` and records `dropbearmulti` and `dropbearmulti.SHA256SUM` inside it. The exact historical download command and the exact binary transfer command from the PC to the router were not retained.

An equivalent Linux PC download command is:

```sh
wget -O dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz \
  https://bitfab.org/dropbear-static-builds/dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz
```

The archive was unpacked to obtain the multi-call executable, which was deployed on the router as `/data/dropbearmulti`.

The recorded SHA-256 above is for the deployed router binary, not the compressed archive. The archive checksum was not preserved.

## Host key

The Ed25519 host key is stored on the router at:

```text
/data/dropbear_ed25519_host_key
```

The private key is not included in this repository.

## Firewall

The SSH allow rule was:

```sh
iptables -I fwInBypass 3 -i bdg2 -s 192.168.29.0/24 -p tcp --dport 22 -j ACCEPT
```

The equivalent rule was verified in the `fwInBypass` chain.

## Startup script: `/scripts/ssh.sh`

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

The script was made executable:

```sh
chmod 755 /scripts/ssh.sh
```

The `/scripts` runner was already present because `/etc/init.d/rcS` had been edited earlier as part of the permanent-Telnet-access work. The SSH setup reused that existing runner; it did not create the boot mechanism from scratch. The relevant block in the supplied edited `rcS` is:

```sh
for i in /scripts/*.sh; do
    if [ -x "$i" ]; then
        echo "Executing custom script: $i"
        "$i" &
    fi
done
```

At boot, this loop launches executable shell scripts from `/scripts` in the background. `/scripts/ssh.sh` is therefore started because it was placed in that directory and made executable with `chmod 755`. The SSH persistence described here depends on the earlier permanent-Telnet setup and its `rcS` modification. It must not be presented as working automatically on an untouched stock firmware image.

## Multi-call invocation

The deployed executable is a multi-call binary. The startup script invokes its `dropbear` applet:

```sh
/data/dropbearmulti dropbear -r /data/dropbear_ed25519_host_key \
  -p 192.168.29.1:22 -P /data/dropbear.pid
```

## Shell prompt change

This block was added to `/etc/profile`:

```sh
# Set a distinct prompt for SSH and Telnet sessions
if [ -n "$SSH_CONNECTION" ]; then
    PS1='SSH> '
else
    PS1='TELNET> '
fi
export PS1
```

## Connection and verification

From the LAN PC:

```sh
ssh root@192.168.29.1
```

Inside the SSH session:

```sh
id
echo "$SSH_CONNECTION"
```

Recorded successful results:

- Root UID `0` was confirmed.
- The SSH connection environment variable was present.
- Root SSH login succeeded.
- SSH remained accessible after reboot.
- Existing Telnet recovery remained accessible after reboot.

## Earlier prerequisite and existing components

The permanent-Telnet-access work came first and included the custom `/etc/init.d/rcS` runner shown above. The SSH setup depends on it. The SSH-specific work did not need to add another boot hook.

The following components were left untouched during the SSH-specific work:

- `/scripts/service.sh`
- Telnet watchdog and recovery startup
- TR-069/ACS startup and configuration
- Firmware update scripts
- NAND, MTD, and UBI partitions
