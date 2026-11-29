# Lane 2: root SSH on 55A6NV / 55A60QUV

**Status:** CONFIRMED live on the owner's TV, 2026-11-29. **Scope:** Hisense
55A6NV (reported platform model `55A60QUV`), MTK9603, VIDAA 9.0,
`V0000.09.60L.Q0623`, ARMv7 userland. Do not apply this runbook to a different
firmware or model without rechecking each assumption.

## Result

The Lane 1 FaaS fetcher runs as uid 314 and can stage a standard IPK. The TV's
Superwatch operation 82 then installs it; the package `postinst` runs as root.
The IPK places a statically built ARMv7 Dropbear and the notebook's **public**
key under `/APPS/.alvidaa-lane2ssh`, then starts key-only root SSH on TCP 2222.
On this run, the root shell returned `Uid: 0 0 0 0` from
`/proc/self/status`. The firewall status limited new TCP 2222 connections to
the notebook at `192.168.15.99`.

The daemon has no boot hook: root SSH is available for the current boot only.
The private client key remains on the notebook at
`server/keys/tv_root_ed25519`; the package contains its matching public key.

## Follow-up SSH connection

On 2026-11-29, the owner connected directly from the notebook to TV
`192.168.15.30:2222` using `server/keys/tv_root_ed25519`. SSH presented host
key fingerprint `SHA256:M5LWKzonhU4FTb7JYA1xmtZvirXEsQ0cKuE7oOte66w`; after
the stale `known_hosts` entry was removed, the owner accepted the new key and
reached the root shell. The shell banner reported
`t-apollo-dev-2102-linux-83-001-243-001-309-U96-IR-mtk16587-12`. The owner
confirmed the system information screen still reports
`V0000.09.60L.Q0623` (see [firmware fingerprint](./01-firmware-fingerprint.md)).

`id` is not installed in that shell (`-sh: id: command not found`), but
`cat /proc/self/status` showed `Uid: 0 0 0 0` and `Gid: 0 0 0 0`. A connection
attempt to notebook IP `192.168.15.99:2222` was refused, as expected: `.99` is
the permitted client address, while `.30` is the TV host. The host-key change
was accepted by the owner; its cause was not independently established.

## Evidence and failure analysis

- `/var/local` is mounted `rw,nosuid,nodev,noexec`; `chmod +x` cannot make the
  known direct `rc.local` launch of `/var/local/otaTest.sh` work. The hook was
  absent. Do not use this path for this firmware.
- The browser `fileWrite` / “INSTALL AS APP” route is denied by `appconfig`
  (`503 client request permission check error`). The Lane 1 fetcher works as
  uid 314, but is not itself root.
- Superwatch operation 82 is the working privilege boundary. Older records
  showed root `postinst` execution followed by failure because a binary was
  placed on `noexec` `/var/local`; the corrected package runs from `/APPS`.
- First package attempt was malformed: one gzip tar instead of a Debian IPK.
  `opkg` rejected it before `postinst` (`Failed to extract control.tar.*`).
  The working archive is `ar` with exactly `debian-binary`, `control.tar.gz`,
  and `data.tar.gz`.
- The malformed attempt left `/tmp/ipk_install_status` with only
  `[tv.vidaa.app.alvidaa.ssh]step:opkg_install`. The installer now clears this
  exact status only if it is older than two minutes and there is no
  `/tmp/ipk_install_result`; any other collision stops the install for review.
- After the successful operation, `/tmp/ipk_install_result` existed but was
  empty (0 bytes), while the status file said `step:finish`. The installer
  reported Dropbear running, the port was listening, and SSH returned uid 0.
  Treat an empty result file as inconclusive; use the full verification below.
- The TV does not have `id` in the SSH command PATH. Use shell built-ins to
  read `/proc/self/status`; `server/tv` also supplies a usable PATH for ordinary
  commands, but does not add missing applets.
- Opkg leaves the three package data files under
  `/APPS/pkgs/APPS/.alvidaa-lane2ssh` after this successful install; the
  `postinst` copies them to `/APPS/.alvidaa-lane2ssh`. The preflight now treats
  that extraction directory as an existing-install collision on a later run.
  Do not delete or overwrite it as a retry shortcut.

## Reproduction for an agent

Read `AGENTS.md`, this file, the [model README](../README.md),
[`findings/05-lane2-after-reset.md`](./05-lane2-after-reset.md), and
[`tools/a6nv/README.md`](../../../../../tools/a6nv/README.md) first. Preserve
the owner's uncommitted files. Keep the TV and notebook on the same LAN, and
use the current DHCP addresses. This recorded session used notebook
`192.168.15.99`, TV `192.168.15.30`, and HTTP server port `8765`.

### 1. Confirm the exact target and Lane 1

Use the live browser report to confirm model `55A60QUV`, SoC `MTK9603`, and
firmware `V0000.09.60L.Q0623`. Keep the TV on and the Alvidaa Home page usable.
The paired MQTT client permits only one connected server. ICMP may be disabled;
test the known TV services over TCP instead of relying on `ping`:

```sh
TV_HOST=192.168.15.30
for port in 36669 18400 2222; do
  timeout 1 bash -c "</dev/tcp/$TV_HOST/$port" 2>/dev/null \
    && printf '%s open\n' "$port" || printf '%s closed\n' "$port"
done
```

Before installation, 36669 and 18400 were open and 2222 was closed. If the
notebook or TV address differs, update the target and the notebook firewall
address in `tools/a6nv/make_ssh_ipk.py` and the installer page before building.

### 2. Build and inspect the IPK

From the repository root:

```sh
tools/a6nv/build_dropbear.sh
python3 tools/a6nv/make_ssh_ipk.py
cp /tmp/alvidaa-lane2-build/alvidaa-lane2ssh.ipk launcher/outputs/
file launcher/outputs/alvidaa-lane2ssh.ipk
ar t launcher/outputs/alvidaa-lane2ssh.ipk
```

Expected: ELF32 ARM EABI5 static Dropbear binaries; an IPK identified as a
Debian binary package; and exactly these archive members:
`debian-binary`, `control.tar.gz`, `data.tar.gz`. The builder verifies that the
public key matches `server/keys/tv_root_ed25519` and refuses to package the
private key. Confirm the Alvidaa server serves the package (HTTP 200) before
opening the install page.

### 3. Run the guarded installation

Open the page on the TV through the already-running server. Opening the page
automatically runs a preflight; if it finds an unrecognized file, an existing
installation, or an active port, it stops and reports without installing.

```sh
curl 'http://192.168.15.99:8765/api/open?url=http%3A%2F%2F192.168.15.99%3A8765%2Finstall-lane2-ssh.html'
```

Read the newest `lane2-ssh-preflight` or `lane2-ssh-install` record in
`server/probe-report.json`. The first installation attempt must report the
FaaS identity as uid 314 and no existing Lane 2 files. A stale opkg status is
cleared only under the narrow condition described above. Never bypass a
preflight collision by deleting files manually without inspecting their owner,
content, timestamp, and any matching result file.

On success, expected evidence includes Superwatch socket reply `12:0` (the
session ID is random), `step:finish`, `dropbear=running`, staging IPK removed,
and the postinst log. The data extraction folder may remain under
`/APPS/pkgs/APPS/.alvidaa-lane2ssh`; it is not the daemon's active directory.
A blank `ipk_install_result` alone is not a failure if these later checks pass.

### 4. Verify root from the notebook

First confirm TCP 2222 is reachable. Then use the repository wrapper with the
TV's current address. Do not treat SSH authentication alone as proof of root:

```sh
TV_HOST=192.168.15.30 ./server/tv 'while IFS= read -r line; do case "$line" in Uid:*) printf "%s\n" "$line"; break;; esac; done < /proc/self/status; printf "shell_uid=%s\n" "$UID"'
```

Expected output contains `Uid: 0 0 0 0` and `shell_uid=0`. On this firmware,
`./server/tv 'id'` reaches the remote shell but returns `id: command not found`.
The explicit BusyBox path is `/usr/local/bin/busybox`.

### 5. Reversibility and next boot

Dropbear and the generated host key live on `/APPS`; no read-only or system
partition was changed. The daemon is not started automatically after reboot.
Before reboot, it can be stopped with the recorded PID:

```sh
TV_HOST=192.168.15.30 ./server/tv 'kill "$(/usr/local/bin/busybox cat /APPS/.alvidaa-lane2ssh/dropbear.pid)"'
```

After a reboot, assume port 2222 is unavailable until checked. The next
separate task, if desired, is to design and test a reversible re-arm for this
exact firmware; do not add the `/var/local/otaTest.sh` hook, alter
`/APPS/pkgs/NewUpdatedIPK.txt`, or write to system partitions.

## Artifacts

- [ARMv7 Dropbear builder](../../../../../tools/a6nv/build_dropbear.sh)
- [IPK builder](../../../../../tools/a6nv/make_ssh_ipk.py)
- [Installer page](../../../../../launcher/install-lane2-ssh.html)
- [Preflight module](../../../../../launcher/install-lane2-ssh-preflight.js)
- [Installer module](../../../../../launcher/install-lane2-ssh.js)
- [Setup and teardown notes](../../../../../tools/a6nv/README.md)
