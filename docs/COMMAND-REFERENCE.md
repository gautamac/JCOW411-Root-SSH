# Command Reference for the Working Setup

This file lists commands that belong to the deployed configuration or its recorded verification. It does not introduce alternative installation methods.

## Dropbear download source

- Source directory: https://bitfab.org/dropbear-static-builds/
- Archive: `dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz`
- Direct download: https://bitfab.org/dropbear-static-builds/dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz
- Historical local archive name: `dropbear-arm-eabi.tgz`
- Extracted multi-call executable deployed on router: `/data/dropbearmulti`

Equivalent download command on a Linux PC:

```sh
wget -O dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz \
  https://bitfab.org/dropbear-static-builds/dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz
```

The exact historical download command and PC-to-router transfer command were not retained. The archive checksum was also not preserved. The SHA-256 below is for the deployed router binary.

## Router shell — verify the deployed binary

```sh
ls -l /data/dropbearmulti
sha256sum /data/dropbearmulti
```

Recorded deployed-binary SHA-256:

```text
6e76f91ad0ee28757e3f220335a6ba48e270b9062adaf0084e4f3ab59c2ce916
```

## Router shell — check the Dropbear process

```sh
ps w | grep '[d]ropbearmulti'
```

## Router shell — inspect the firewall

```sh
iptables -L fwInBypass -n --line-numbers
```

Rule used:

```sh
iptables -I fwInBypass 3 -i bdg2 -s 192.168.29.0/24 -p tcp --dport 22 -j ACCEPT
```

## Boot-persistence prerequisite

The SSH startup script is launched by a custom runner that was already added to `/etc/init.d/rcS` during the earlier permanent-Telnet-access work. The relevant block is:

```sh
for i in /scripts/*.sh; do
    if [ -x "$i" ]; then
        echo "Executing custom script: $i"
        "$i" &
    fi
done
```

This prerequisite means the documented SSH persistence is not a stock-firmware-only procedure. The runner must already be present and active.

## Router shell — startup script

```sh
ls -l /scripts/ssh.sh
chmod 755 /scripts/ssh.sh
```

## Router shell — inspect the startup log

```sh
cat /data/dropbear-start.log
```

## PC — connect to the router

```sh
ssh root@192.168.29.1
```

## SSH session — verify root and connection details

```sh
id
echo "$SSH_CONNECTION"
```

## Router shell — inspect the prompt configuration

```sh
grep -n -A5 -B1 'distinct prompt' /etc/profile
```

## Git — publish the documentation

```sh
git add README.md docs/ SECURITY.md .gitignore
git status
git diff --cached
git commit -m "Document working JCOW411 root SSH setup"
git push -u origin main
```

Before committing, inspect the staged files. Do not add private keys, passwords, router backups, configuration dumps, or logs containing secrets.
