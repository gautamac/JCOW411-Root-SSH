# JioFiber JCOW411 — Persistent Root SSH Access

यह repository JioFiber JCOW411 (firmware 2.21) पर successfully configured और tested Root SSH setup का record है। इसमें केवल वही configuration और steps रखे गए हैं जो इस router पर लगाए गए और काम करते हुए verify हुए।

## Device

| Detail | Tested value |
|---|---|
| Router | JioFiber JCOW411 |
| Firmware | `ARCNTF1_JCOW411_R2.21` (2.21) |
| Hardware revision | V01 |
| CPU architecture | ARMv7 |
| Kernel | Linux 4.1.52 |
| SSH server | Dropbear multi-call v2020.81 |
| Dropbear binary | `/data/dropbearmulti` |
| SSH host key | `/data/dropbear_ed25519_host_key` |
| Startup script | `/scripts/ssh.sh` |
| SSH port | TCP 22 |
| LAN bridge | `bdg2` |
| Tested router LAN IP | `192.168.29.1` |

> IP address और subnet इस tested setup के हैं। अपने router पर लागू करते समय अपने LAN values इस्तेमाल करें।

## Original root-access reference

Root/Telnet access की शुरुआती research के लिए इस्तेमाल की गई repository:

- **JF-ROUTER:** https://github.com/Naitik1208/JF-ROUTER

इस project में उस reference के आधार पर मिले root access के बाद JCOW411 पर Dropbear SSH, firewall rule और persistent startup configuration अलग से की गई।

## इस setup में वास्तव में क्या किया गया

1. Dropbear multi-call ARM binary को `/data/dropbearmulti` पर रखा।
2. Ed25519 host key को `/data/dropbear_ed25519_host_key` पर रखा।
3. LAN से SSH access के लिए `fwInBypass` firewall rule लगाया।
4. `/scripts/ssh.sh` startup script बनाया।
5. Script को executable बनाया; router का existing startup runner `/scripts` scripts को boot पर चलाता है।
6. Root SSH login किया और root identity verify की।
7. Router reboot किया और SSH दोबारा connect करके persistence verify की।
8. Existing Telnet recovery access को जस का तस रखा और reboot के बाद वह भी working verify हुआ।
9. `/etc/profile` में SSH और Telnet के लिए अलग prompts लगाए।

## Dropbear binary — deployed file details

Router पर इस्तेमाल की गई binary:

- Path: `/data/dropbearmulti`
- Version: `v2020.81`
- Type: static ARM multi-call binary
- SHA-256:

```text
6e76f91ad0ee28757e3f220335a6ba48e270b9062adaf0084e4f3ab59c2ce916
```

## Dropbear कहाँ से download किया गया था — मुख्य source

Working Dropbear binary **BitFab के prebuilt static builds** से ली गई थी:

- **Download directory:** https://bitfab.org/dropbear-static-builds/
- **इस directory में उपलब्ध matching ARM archive:** `dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz`
- **Direct archive URL:** https://bitfab.org/dropbear-static-builds/dropbear-v2020.81-arm-none-linux-gnueabi-static.tgz
- **Version:** Dropbear v2020.81
- **Target:** ARM `gnueabi`, static build

Project के पुराने download record में local archive का नाम `dropbear-arm-eabi.tgz` दर्ज है और उसमें `dropbearmulti` तथा `dropbearmulti.SHA256SUM` का उल्लेख है। यह local filename संभवतः download के समय रखा गया नाम था; इसलिए इसे BitFab directory में दिख रहे archive filename से अलग बताया गया है। BitFab की directory listing में v2020.81 का ARM static archive मौजूद है।

### Download और deployment का documented flow

1. PC पर BitFab की ऊपर दी गई download directory से v2020.81 का ARM static archive लिया गया।
2. Archive से `dropbearmulti` multi-call executable निकाला गया।
3. उसी executable को router के persistent `/data` क्षेत्र में `/data/dropbearmulti` नाम से रखा गया।
4. Router पर इसी binary को multi-call form में चलाया गया: `$DROPBEAR dropbear ...` — यानी executable के बाद `dropbear` applet argument दिया गया।
5. Dropbear को Ed25519 host key के साथ `192.168.29.1:22` पर listen कराया गया और PID file `/data/dropbear.pid` में रखी गई।
6. इस invocation को `/scripts/ssh.sh` में रखा गया ताकि router के existing `/scripts` boot runner से start हो सके।
7. Root SSH login और reboot के बाद SSH availability सफलतापूर्वक verify हुई।

Deployed router binary का recorded SHA-256:

```text
6e76f91ad0ee28757e3f220335a6ba48e270b9062adaf0084e4f3ab59c2ce916
```

**महत्वपूर्ण:** यह SHA-256 router पर मौजूद deployed `/data/dropbearmulti` का fingerprint है। पुराने record में downloaded archive का SHA-256 अलग से दर्ज नहीं है। Archive का BitFab download URL ऊपर दिया है; historical local filename `dropbear-arm-eabi.tgz` था।

Dropbear upstream project: https://github.com/mkj/dropbear

## Persistent startup script

Router पर `/scripts/ssh.sh` में यह code रखा गया:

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

Startup script executable किया गया:

```sh
chmod 755 /scripts/ssh.sh
```

इस setup में `/etc/init.d/rcS` को edit नहीं किया गया। Existing boot script runner `/scripts` में executable scripts चलाता है।

> Script में `192.168.29.0/24`, `bdg2`, और `192.168.29.1` tested LAN settings हैं। दूसरे router/LAN पर इन्हें verify और adjust किए बिना copy न करें।

## Firewall rule

SSH के लिए लगाया और verify किया गया rule:

```sh
iptables -I fwInBypass 3 -i bdg2 -s 192.168.29.0/24 -p tcp --dport 22 -j ACCEPT
```

Startup script rule पहले check करता है और absent होने पर ही insert करता है। इससे हर boot पर duplicate rule add नहीं होना चाहिए।

## SSH login

LAN से connected PC पर:

```sh
ssh root@192.168.29.1
```

## Successful verification

SSH session के अंदर:

```sh
id
echo "$SSH_CONNECTION"
```

इस setup में ये checks किए गए:

- SSH से root login सफल हुआ।
- `id` output में root UID `0` verify हुआ।
- `SSH_CONNECTION` environment variable मौजूद था।
- Router reboot के बाद SSH दोबारा connect हुआ।
- Router reboot के बाद existing Telnet recovery access भी काम करता रहा।

## SSH और Telnet prompt

`/etc/profile` में यह block जोड़ा गया:

```sh
# Set a distinct prompt for SSH and Telnet sessions
if [ -n "$SSH_CONNECTION" ]; then
    PS1='SSH> '
else
    PS1='TELNET> '
fi
export PS1
```

Verified prompt:
- SSH login: `SSH>`
- Telnet login: `TELNET>`

## Runtime verification commands

Router shell में:

```sh
# Dropbear process
ps w | grep '[d]ropbearmulti'

# Firewall rule
iptables -L fwInBypass -n --line-numbers

# Startup script and binary
ls -l /scripts/ssh.sh /data/dropbearmulti

# Startup log
cat /data/dropbear-start.log
```

PC से SSH:

```sh
ssh root@192.168.29.1
```

SSH login के बाद:

```sh
id
echo "$SSH_CONNECTION"
```

## क्या इस काम में नहीं बदला गया

- `/scripts/service.sh` — Telnet watchdog/recovery को नहीं बदला।
- Telnet startup/recovery mechanism को नहीं बदला।
- Vendor TR-069/ACS scripts/configuration को disable या modify नहीं किया।
- Firmware flashing, NAND, MTD या UBI partitions को नहीं छुआ।
- Router firmware replace नहीं किया।

## Security

- SSH rule केवल LAN subnet और `bdg2` interface के लिए है।
- Internet/WAN से port 22 expose न करें।
- `/data/dropbear_ed25519_host_key` private key है; इसे GitHub पर upload न करें।
- Root password, password hashes, ACS credentials, serial identifiers, router config dumps और full flash backups repository में न डालें।
- `.gitignore` common sensitive files को exclude करता है, फिर भी commit से पहले `git status` और staged files manually check करें।

## Repository contents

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
