# Command reference

These commands document the project setup; they are not a universal installer. Verify the device, interface, paths and firewall chain before using them.

## Router — verification

```sh
uname -a
id
ip addr show dev bdg2
iptables -L fwInBypass -n --line-numbers
ps w | grep '[d]ropbearmulti'
ls -l /data/dropbearmulti /data/dropbear_ed25519_host_key /scripts/ssh.sh
```

## Router — firewall rule

```sh
iptables -I fwInBypass 3 -i bdg2 -s 192.168.29.0/24 -p tcp --dport 22 -j ACCEPT
```

## Router — enable startup script

Create `/scripts/ssh.sh` with the contents in [IMPLEMENTATION.md](IMPLEMENTATION.md), then:

```sh
chmod 755 /scripts/ssh.sh
```

## PC — connect

```sh
ssh root@192.168.29.1
```

## PC — verify binary hash

```sh
sha256sum dropbearmulti
```

Expected hash:

```text
6e76f91ad0ee28757e3f220335a6ba48e270b9062adaf0084e4f3ab59c2ce916
```

## PC — publish documentation

After creating an empty GitHub repository and cloning it locally:

```sh
git add README.md docs/ SECURITY.md .gitignore
git status
git diff --cached
git commit -m "Document persistent root SSH setup"
git push -u origin main
```

Review staged files before committing. Never stage router backups, keys, credentials, config dumps or logs.
