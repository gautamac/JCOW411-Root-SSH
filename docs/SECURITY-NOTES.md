# Security and operational notes

## Never publish secrets

Do not commit:
- `/data/dropbear_ed25519_host_key` (private SSH host key)
- Router root password or password hashes
- TR-069/ACS usernames, passwords, certificates, private keys or serial identifiers
- Complete configuration dumps such as `teamf1.cfg.ascii`
- Flash/NAND backups, NVRAM dumps, partition images
- Logs containing credentials, identifiers, public IP addresses or tokens
- Your PC's private SSH keys

Review every file before making the repository public. The `.gitignore` file blocks common sensitive file types, but it is not a substitute for manual review.

## LAN-only management

The documented firewall rule restricts SSH to the LAN interface and subnet. Do not forward TCP/22 from the Internet or expose Dropbear on the WAN interface.

## Preserve recovery

The existing Telnet access was retained as a recovery path. Do not alter `/scripts/service.sh` or Telnet startup/watchdog during routine SSH maintenance.

## TR-069 and firmware updates

TR-069/ACS configuration was present, including a Jio ACS endpoint and periodic-inform settings. During one runtime check `dimclient` was not running, but vendor keepalive/startup code exists. Therefore, this project does not claim that ACS is disabled or that remote firmware updates are impossible.

Firmware-check, signature-verification and post-upgrade scripts were identified for further review. Do not run flashing or post-upgrade scripts as part of SSH installation.

## Before future changes

1. Confirm root Telnet recovery still works.
2. Preserve verified full-device backups off the router.
3. Record hashes before and after changes.
4. Make one change at a time.
5. Test a new SSH login before closing the existing recovery session.
6. Do not reboot until startup and recovery paths have been checked.
