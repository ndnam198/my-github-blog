+++
date = '2026-12-11T21:00:00+07:00'
draft = false
title = 'Turning an Old Galaxy Note 20 Ultra into an Always-On Linux Server'
tags = ["android", "magisk", "debian", "tailscale", "beszel", "self-hosting"]
categories = ["Homelab", "Linux"]
+++

My Galaxy Note 20 Ultra spent two years in a drawer. Snapdragon 865, 11 GB of RAM, 256 GB of storage, a built-in UPS (the battery), and it uses about as much power as a night light. That's a better spec sheet than half the cheap VPS plans I've paid for, so I rooted it, put Debian on it, and now it runs my remote dev environment 24/7. I call it `ssnote20`.

It mostly worked. The parts that didn't work are why this post exists.

> **TL;DR** — Root with Magisk, run Debian 13 in a chroot (`chroot-distro`), start everything from one Magisk `service.d` script (no systemd, no Docker on a 4.19 kernel), reach it only over Tailscale in userspace mode, cap the battery at 85%, and let Beszel ping Telegram when it goes offline, gets hot or runs low.

## Why an old phone

Compared to a Raspberry Pi or a tiny VPS, an old flagship gets you:

| | Old flagship phone | Raspberry Pi 5 | Small ARM VPS |
|---|---|---|---|
| CPU | Snapdragon 865 (8 cores) | Cortex-A76 (4 cores) | 1–4 shared vCPUs |
| RAM | ~11 GB | 4–8 GB | 1–24 GB |
| Storage | 256 GB UFS | SD card / NVMe hat | 20–200 GB |
| Built-in battery backup | yes | no | n/a |
| Cost | already paid for | buy one | monthly bill |

The trade-offs are real though: an old Android kernel, no systemd, and a lithium battery that's plugged in forever. The rest of this post deals with those three.

Here's how it all fits together:

```mermaid
flowchart LR
    Mac[MacBook] -- tailnet --> TS
    Hub[Beszel hub on a VPS] -- tailnet / SSH --> TS
    Hub -- alerts --> TG[Telegram bot]
    subgraph Phone[ssnote20 - Android 13 + Magisk]
        Boot[service.d boot script] --> Chroot
        subgraph Chroot[Debian 13 chroot]
            TS[tailscaled userspace] --> L[127.0.0.1]
            L --> SSHD[sshd]
            L --> Orca[Orca server]
            L --> Agent[Beszel agent]
        end
    end
```

## What you need

- **The phone:** mine is the Korean SM-N986N (Note 20 Ultra 5G), Android 13 / One UI 5.1, kernel 4.19, aarch64. Korean and US Snapdragon models differ in how unlockable they are, so check your exact model number first.
- **A computer** with `adb` and a way to flash Samsung firmware (Odin or one of its open-source clones).
- **[samloader](https://github.com/topjohnwu/samloader-rs)** to download the stock firmware.
- **A stable 5V/2A charger.** Not a fast charger. More on that in the battery section.
- **A Tailscale account** and, optionally, a cheap VPS for the monitoring hub.

## Step 1: Root with Magisk

Rooting a Samsung is the usual Magisk dance: unlock the bootloader, grab the stock firmware, patch it with the Magisk app, flash the patched file. I'm not repeating the [official guide](https://topjohnwu.github.io/Magisk/install.html), only the parts that cost me time.

**Downloading firmware.** samloader v2.2.0 failed during the pre-flight check on the `super` partition with a CSC error (see samloader-rs issues [#51](https://github.com/topjohnwu/samloader-rs/issues/51) and [#43](https://github.com/topjohnwu/samloader-rs/issues/43)). Downgrading to **v2.1.0** worked on the first try. If the latest release fails on you, try the previous one before you go debugging your CSC.

**Unlocking the bootloader.** Power the phone off, hold **Vol Up + Vol Down**, and plug in the USB cable. That gets you to the download-mode warning screen where a long press on Vol Up starts the unlock. Unlocking wipes the phone, so back up first.

**Getting back to download mode later.** Once you have adb working, this is much nicer than the button combo and skips the blue warning screen:

```bash
adb reboot download
```

I ended up on **Magisk 31.1**. After flashing, open the Magisk app, let it finish setup, and you have root.

## Step 2: Debian in a chroot

A chroot is "run programs with a different `/`". Android's kernel keeps running everything; Debian just brings its own userland (apt, bash, glibc). No virtualization, no overhead.

I used the Magisk module **[chroot-distro](https://github.com/Magisk-Modules-Alt-Repo/chroot-distro)** to install **Debian 13 (trixie)**. It handles downloading the rootfs and mounting `/proc`, `/sys`, `/dev` and friends. Three things bit me:

**1. The v2.1.0 release left the rootfs in a subfolder.** The archive has a top-level folder, and that release didn't move the files out of it, so the "installed" distro had no `/bin` at the root. The script from `main` (commit `eaa7368`) fixes it, so I used that instead of the release.

**2. `android-bind` is on by default, and you probably want it off.** This option bind-mounts Android's filesystems into the distro, including `/data` and `/efs` **read-write**. `/efs` holds things like the phone's IMEI and calibration data. One bad `rm -rf` inside Debian and you've damaged Android, not just the chroot. I turned it off; the chroot only sees its own files.

**3. Broken lines in `/etc/group`.** The script appends Android group IDs (the ones that grant network access, for example) to `/etc/group`, and some came out malformed, like a bare `3003 aid_inet`. Tools that parse the file complain. Delete the broken lines and recreate the groups properly:

```bash
# inside the chroot, after removing the malformed lines
groupadd -g 3003 aid_inet
usermod -aG aid_inet <user>
```

Without `aid_inet`, a non-root user in the chroot can't open network sockets at all. Android's kernel enforces that group (it's the "paranoid network" patch).

### The `Required key not available` mystery

This one took the longest. Logging in as a normal user and creating a file failed with:

```text
touch: cannot touch 'test': Required key not available
```

That's `ENOKEY`. Android encrypts `/data` with **file-based encryption (FBE)**: each directory is tied to a key in the kernel keyring. Debian's PAM stack runs `pam_keyinit`, which gives your session a **fresh, empty session keyring**. Your process can no longer see the key that unlocks the directories it's writing into, so the kernel refuses.

The fix is to keep PAM from swapping the keyring:

```bash
# inside the chroot: comment out pam_keyinit everywhere
sed -i 's/^\(session.*pam_keyinit.so.*\)$/# \1/' /etc/pam.d/*
```

And when you enter the distro by hand, use plain `chroot` instead of a login wrapper that goes through PAM. For services, I skip PAM entirely with `setpriv` (next section).

## Step 3: One boot script instead of systemd

Debian inside a chroot is not PID 1, so systemd doesn't run. Android's `init` is PID 1, and you don't want to touch that. Magisk gives you a hook instead: any executable in `/data/adb/service.d/` runs at boot in **late_start service mode**, which per the [Magisk docs](https://topjohnwu.github.io/Magisk/guides.html#boot-scripts) is non-blocking. Your script can wait and sleep without holding up the boot.

So the whole "init system" is one shell script. Here's a sanitized version, split in two. First, wait for Android and mount the distro:

```sh
#!/system/bin/sh
# /data/adb/service.d/ssnote20.sh
ROOTFS=<path-to-debian-rootfs>
LOG=/data/local/tmp/ssnote20-boot.log

until [ "$(getprop sys.boot_completed)" = "1" ]; do sleep 5; done
sleep 15   # give the network a moment

for d in proc sys dev dev/pts; do
  mountpoint -q "$ROOTFS/$d" || mount --bind "/$d" "$ROOTFS/$d"
done
mountpoint -q "$ROOTFS/run" || mount -t tmpfs tmpfs "$ROOTFS/run"

in_chroot() { chroot "$ROOTFS" /usr/bin/env -i PATH=/usr/sbin:/usr/bin:/sbin:/bin "$@"; }
```

Then start the services. Root ones run directly; user-level ones drop privileges with `setpriv`:

```sh
mkdir -p "$ROOTFS/run/sshd" && chmod 755 "$ROOTFS/run/sshd"
in_chroot /usr/sbin/sshd >>"$LOG" 2>&1

mkdir -p "$ROOTFS/run/tailscale"
in_chroot /usr/sbin/tailscaled --tun=userspace-networking \
  --state=/var/lib/tailscale/tailscaled.state \
  --socket=/run/tailscale/tailscaled.sock >>"$LOG" 2>&1 &

as_user() { in_chroot setpriv --reuid=<user> --regid=<user> --init-groups \
  env HOME=/home/<user> USER=<user> "$@"; }

as_user <orca-server-command> >>"$LOG" 2>&1 &
as_user env LISTEN=127.0.0.1:45876 PRIMARY_SENSOR=battery KEY="<hub-public-key>" \
  /home/<user>/.local/bin/beszel-agent >>"$LOG" 2>&1 &
```

Why each odd line is there:

- **`/run/sshd` must be `chmod 755`.** `/run` is a fresh tmpfs every boot, and sshd refuses to start if its privilege-separation directory is missing or has loose permissions.
- **sshd is key-only.** `PasswordAuthentication no` in `sshd_config`. The phone is only reachable over the tailnet anyway, but there's no reason to allow passwords.
- **`setpriv` instead of `su` or `runuser`.** Both of those go through PAM, which brings the FBE keyring problem back. `setpriv` just switches UID/GID and groups, no PAM involved. `--init-groups` matters: without it the user loses `aid_inet` and can't open sockets.

In practice, SSH is up about **1 minute** after the phone boots, and everything else about **2 minutes** after.

## Step 4: Remote access with Tailscale

I installed Tailscale **inside Debian** from the official `pkgs.tailscale.com` trixie repo, not the Android app. The key flag is `--tun=userspace-networking`:

- **No TUN device, no routes.** In normal mode tailscaled creates a network interface and edits the routing table. On Android that fights with the OS's own routing rules (and with the Android VPN slot). In userspace mode, tailscaled is just a process with a network stack inside it.
- **Inbound tailnet connections land on loopback.** When something on the tailnet connects to the phone's tailnet IP on port 22, tailscaled hands that connection to `127.0.0.1:22`. So every service binds to `127.0.0.1` only.

The result: the services are reachable from my tailnet and nowhere else. The phone sits behind my home router's NAT with no port forwards, so there's nothing exposed to the internet.

First-time login, inside the chroot:

```bash
tailscale --socket=/run/tailscale/tailscaled.sock up
# open the printed URL, approve the device
```

From the MacBook, it's then just:

```bash
ssh <user>@<tailscale-ip>
```

> One catch with userspace mode: **outbound** connections from other programs in the chroot don't go over the tailnet automatically. They'd need tailscaled's SOCKS5/HTTP proxy. For me that's fine, because the phone only needs to *receive* tailnet connections.

## What I use it for

The phone runs an **Orca server**, a remote dev environment I manage from my MacBook, with **Claude Code** and **Codex CLI** as the coding agents. The MacBook stays the UI; the phone does the long-running agent sessions, builds and git work, and it doesn't care if I close the laptop lid.

## What doesn't work

### Docker

Docker needs kernel features that this 4.19 Android kernel was built without:

| Missing kernel config | Docker needs it for |
|---|---|
| `CONFIG_PID_NS`, `CONFIG_IPC_NS`, `CONFIG_USER_NS` | container process, IPC and user isolation |
| `CONFIG_VETH` | container networking |
| `CONFIG_CGROUP_DEVICE`, `CONFIG_CGROUP_PIDS` | device and process-count limits |

You can check your own phone with `zcat /proc/config.gz | grep -E 'NS=|VETH|CGROUP_(DEVICE|PIDS)'`. The only real fix is building a custom kernel, which on a phone that's also your server is a hobby of its own. I'm living without Docker: everything runs as plain processes in the chroot.

The same missing namespaces are why **Codex's sandbox doesn't start** here. It uses bubblewrap, which needs those namespaces too. That's one more reason the phone holds nothing I'd mind an agent breaking.

### systemd

Covered above. Debian's packages ship systemd units, and none of them run. When you install something that "just works with `systemctl enable`", you have to read the unit file and translate its `ExecStart` into a line in the boot script.

## Battery safety for 24/7 charging

A lithium battery sitting at 100% and warm all day is how you get a swollen battery. Three things keep this one sane:

**1. A boring charger.** It's permanently plugged into a stable **5V/2A** supply, about **10 W**. No fast charging means less heat, and the phone draws way less than that at idle anyway.

**2. Samsung's "Protect battery".** On One UI 5.1 it caps charging at **85%** (Settings → Battery and device care → Battery → More battery settings). The 80% option only arrives in One UI 6.1. You can confirm it's active from the shell:

```bash
cat /sys/class/power_supply/battery/batt_full_capacity   # 85
```

Gotcha: Protect battery *stops charging* at 85%, it doesn't *discharge* down to 85%. If the battery is at 100% when you turn it on, it stays there until normal use drains it. Unplug it for a while if you want it to settle faster.

**3. Look at it.** This battery has around **1000 charge cycles**. Every now and then I take the case off and check that the back isn't bulging and the phone still lies flat. Temperatures so far have been **25–33 °C**, which is fine.

Quick health check from the MacBook:

```bash
ssh <user>@<tailscale-ip> \
  'cat /sys/class/power_supply/battery/{capacity,temp,status}'
# example output:
# 85
# 297          <- tenths of a degree, so 29.7 °C
# Not charging
```

## Monitoring with Beszel and Telegram alerts

I don't want to SSH in to find out the phone died last Tuesday. **[Beszel](https://beszel.dev)** is a lightweight monitoring tool: a **hub** (web UI + storage) and small **agents** on each machine.

**The hub** (0.21.2) runs on an Oracle Cloud ARM VPS. I installed it from 1Panel's app store. The VPS is on the same tailnet.

**The agent** (0.21.2) runs on the phone. I downloaded the official `linux_arm64` release, verified the checksum against the release's checksum file, and put the binary in the user's home. It runs inside the chroot as the normal user, started by the boot script with three environment variables:

| Variable | Value | Why |
|---|---|---|
| `LISTEN` | `127.0.0.1:45876` | Loopback only; the hub reaches it over Tailscale |
| `KEY` | `<hub-public-key>` | The hub's public key, from "Add system" in the UI |
| `PRIMARY_SENSOR` | `battery` | Shows battery temperature as the system temp |

The hub connects *to* the agent over SSH (that's Beszel's protocol), through the tailnet, and tailscaled forwards it to `127.0.0.1:45876`.

**Why `PRIMARY_SENSOR=battery` works.** The phone exposes the battery temperature as an hwmon device named `battery`. Beszel uses gopsutil, which names each sensor after its hwmon name, so `battery` is a valid sensor key. Battery temp is the one I actually care about on a phone that's always charging.

**Battery % for free.** The agent reads charge level and state from `/sys/class/power_supply` (see `agent/battery/battery_linux.go`), so the battery chart shows up with no extra config.

### Telegram alerts

Beszel sends notifications through [Shoutrrr](https://containrrr.dev/shoutrrr/) URLs. For Telegram:

1. Create a bot with **@BotFather**, copy the token.
2. Send `/start` to your bot.
3. Open `https://api.telegram.org/bot<TOKEN>/getUpdates` and grab `chat.id` from the response.
4. In Beszel → Settings → Notifications, add:

```text
telegram://<token>@telegram?chats=<chat-id>
```

Email alerts are a no-go on my setup: the Beszel image has no `sendmail`, so email only works if you configure an SMTP server. Telegram was less work.

The alerts I set on `ssnote20`:

| Alert | Threshold | Catches |
|---|---|---|
| Status | offline for 5 min | crash, reboot loop, Wi-Fi dropped, tailscaled died |
| Battery | below 33% | charger unplugged or failing |
| Temperature | above 40 °C | heat, a stuck process, the start of battery trouble |
| Disk | above 80% | agents filling the disk with build output |

**The gap:** Beszel only alerts on *low* battery. If an update quietly turns Protect battery off and the phone sits at 100% for weeks, no alert fires. For now I glance at the battery chart: a flat line at 85% is good, anything above ~90% means the cap is off.

## Lessons learned

- **Try the previous release.** samloader v2.2.0 and chroot-distro v2.1.0 both broke in ways the older or newer version didn't. When a tool fails at a weird step, a version swap is cheaper than debugging.
- **Read the defaults of anything that runs as root.** `android-bind` mounting `/efs` read-write into a playground distro was on by default. I only found it because I read the script.
- **Android is not a normal Linux.** FBE keyrings, the `aid_inet` group, no namespaces. Most "Linux on a phone" weirdness comes from one of these.
- **Userspace networking + loopback binding is a nice pattern.** No routing fights, and nothing is reachable unless you're on the tailnet.
- **A server you can't see needs alerts on day one.** "Offline for 5 minutes" in Telegram beats finding out a week later.

Next on the list: a small check for "battery above 90%" so that gap closes, and maybe one day a custom kernel so Docker works. Maybe.

## Sources & further reading

- [Magisk installation guide](https://topjohnwu.github.io/Magisk/install.html) and [Boot scripts (service.d)](https://topjohnwu.github.io/Magisk/guides.html#boot-scripts)
- [samloader-rs](https://github.com/topjohnwu/samloader-rs), issues [#51](https://github.com/topjohnwu/samloader-rs/issues/51) and [#43](https://github.com/topjohnwu/samloader-rs/issues/43)
- [chroot-distro Magisk module](https://github.com/Magisk-Modules-Alt-Repo/chroot-distro)
- [Android file-based encryption](https://source.android.com/docs/security/features/encryption/file-based)
- [Tailscale userspace networking mode](https://tailscale.com/kb/1112/userspace-networking) and [Debian install](https://pkgs.tailscale.com/stable/#debian-trixie)
- [Beszel docs](https://beszel.dev/guide/getting-started) and [environment variables](https://beszel.dev/guide/environment-variables)
- [Shoutrrr Telegram service](https://containrrr.dev/shoutrrr/v0.8/services/telegram/)
