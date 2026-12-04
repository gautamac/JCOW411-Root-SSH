## Original root-access reference

The initial root-access research/guide followed for this project was:

- **JF-ROUTER** — [Naitik1208/JF-ROUTER](https://github.com/Naitik1208/JF-ROUTER)
-
# JioFiber JCOW411 — Persistent Root SSH Access

Community research notes for enabling LAN-only root SSH on the JioFiber JCOW411, firmware 2.21. This is not an official Jio project.

## Tested device and status

- Model: JioFiber JCOW411
- Firmware baseline: `ARCNTF1_JCOW411_R2.21` (2.21)
- Hardware revision: V01
- Platform recorded during research: Broadcom BCM6878-family, ARMv7
- Kernel: Linux 4.1.52
- SSH server: static Dropbear multi-call binary v2020.81
- Binary: `/data/dropbearmulti`
- Host key: `/data/dropbear_ed25519_host_key`
- SSH address/port: `192.168.29.1:22`
- LAN interface/bridge: `bdg2`
- Allowed LAN subnet: `192.168.29.0/24`
- Persistent startup hook: `/scripts/ssh.sh`

**Result:** Root SSH login worked, root identity was verified, and SSH was reported working after a router reboot. Existing Telnet recovery access also remained working.

## What was done

1. Copied a static ARM Dropbear multi-call binary to persistent `/data`.
2. Generated/stored an Ed25519 host key in `/data`.
3. Added a firewall rule allowing TCP/22 only from the LAN subnet through `bdg2`.
4. Created `/scripts/ssh.sh` to add the firewall rule if absent and start Dropbear if not already running.
5. Made the script executable. The existing `/etc/init.d/rcS` script runner executes scripts in `/scripts`; `rcS` itself did not need modification.
6. Verified root login over SSH.
7. Rebooted and checked SSH and Telnet access.
8. Added distinct login prompts: `SSH>` for SSH and `TELNET>` for Telnet.

See [Implementation](docs/IMPLEMENTATION.md), [Command Reference](docs/COMMAND-REFERENCE.md), and [Security Notes](docs/SECURITY-NOTES.md).

## Connect

From a computer connected to the router LAN:

```sh
ssh root@192.168.29.1
```

## Important limitations

- This procedure is specific to the recorded JCOW411 firmware baseline. Do not assume it works on JCOW414 or other firmware.
- SSH is intended to remain LAN-only. Do not expose port 22 to the Internet.
- SCP/SFTP were not enabled; the router lacked the expected `sftp-server` and `scp` utilities. A simple text transfer over SSH was tested, not a complete file-transfer setup.
- This does not replace the vendor firmware or install a full Linux distribution.
- TR-069/ACS was not disabled. The configuration contained a Jio ACS endpoint and periodic informs; `dimclient` was absent during one runtime check, but vendor keepalive/startup code exists.
- No claim is made that custom firmware flashing is supported or that vendor signature checks can be bypassed.

## Recovery

Keep the existing Telnet recovery path intact. Do not modify `/scripts/service.sh`, erase flash partitions, or run firmware flashing scripts based only on this documentation. Preserve verified backups before future firmware or boot changes.
