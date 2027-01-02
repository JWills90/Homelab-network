## Initial Setup: Raspberry Pi 400
1. Wired up and powered on the Raspberry Pi 400.
2. Updated the OS and set up my login details.
3. Ran `sudo apt update` and `sudo apt upgrade` in the terminal.
4. Installed Git with `sudo apt install git` and set my global Git config.
5. Created the GitHub repo and cloned it onto the Pi to link them up.

## SSH Setup & Troubleshooting

I set up passwordless SSH access to my Raspberry Pi 400 so I can manage it from my phone and other devices at home.

What I Did
1. Turned on SSH on the Pi via `sudo raspi-config` → **Interface Options** → **SSH**.
2. Set up an SSH key in **ConnectBot** (Android) since the Pi was rejecting password logins.
3. Added my public key to `~/.ssh/authorized_keys` and locked down permissions (`chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`).

Issues I Hit & How I Fixed Them

Key rejected
Problem: The Pi wouldn't accept my first key (ML-DSA-44/Ed25519).
Fix: Switched to a standard RSA key and updated ~/.ssh/authorized_keys.

Still asked for a password
Problem: I checked the logs (sudo journalctl -u ssh -n 10 --no-pager) and saw Invalid user John williams.
Fix: Changed the username in ConnectBot to johnwilliams (all lowercase, no space).

Result
Passwordless SSH login works from my phone to `johnwilliams@192.168.1.***`.

## Wiring & Switch Troubleshooting ##
Today I tried wiring up the Plusnet Hub to the TP-Link TL-SG105E switch, and the Raspberry Pi 400.

What worked
SSH to the Pi works fine. Plugging straight into Port 1 on the Hub brought eth0 up right away with IP 192.168.1.65, so the Hub ports and cables are both good.

The problem
The switch only showed its green Power light with no port lights. With the switch in the middle, the Pi showed NO-CARRIER. A loopback test (Port 1 to Port 2) also stayed dark.

What I found
The switch needs 9V 0.6A power, but the DVE plug was only 5V 0.5A. I tested a universal adapter (L06BR) set to 9V and still got no port lights. It could be a bad tip or a faulty switch.

Next steps
- Check at work for a 9V 0.6A (or higher) plug.
- If that fails, replace the switch (around £21).
- Leave the Pi plugged straight into the Hub for now and move on to the static IP and Pi-hole setup.

## Adding authentication for git ##
I added the personal access code to the git global config by using **git config --global credential.helper store**

Next steps
This addition to the log is the test to see if it works

What I found 
That didnt seem to work 

I checked it with **cat ~/.git-credentials
and it seemed to show the personal access key stored

Upon a further commit to git I found that it worked and no longer required the personal access key


## Static IP Configuration
Configured a permanent static IP on the Raspberry Pi 400 (`eth0`) using NetworkManager (`nmcli`).

What I did
1. Checked the active connection name with `nmcli connection show` and found `netplan-eth0`.
2. Set the static IP, gateway, and DNS with:
   `sudo nmcli connection modify netplan-eth0 ipv4.method manual ipv4.addresses 192.168.1.65/24 ipv4.gateway 192.168.1.254 ipv4.dns 192.168.1.254`
3. Activated the connection with `sudo nmcli connection up netplan-eth0`.

What I found
`ip a show eth0` confirmed `192.168.1.65/24` is locked in with `valid_lft forever`. Running `ping -c 3 192.168.1.254` returned 0% packet loss (~0.66 ms avg).

Next steps
- Install Pi-hole on the Raspberry Pi 400.

## 2026-12-28 — Pi-hole Install & Device Testing
What I Did
- Installed Pi-hole on the Raspberry Pi 400 (`192.168.1.65`) using `curl -sSL https://install.pi-hole.net | bash`.
- Went with `eth0`, the default upstream DNS, StevenBlack's blocklist, query logging on, and privacy mode `0` (Show everything).
- Checked the admin dashboard works at `http://192.168.1.65:80/admin`.
- Switched DNS manually to `192.168.1.65` on my Android to test it over home Wi-Fi.

Notes
- Manual DNS on my phone is per Wi-Fi network, so it goes back to normal automatically on 4G/5G or away from home.
- Learned that Pi-hole blocks website banners, mobile game ads, and tracking, but can't stop video ads inside apps like YouTube or Netflix since they come from the same domain as the video.

Next Steps
- Test how well the ad blocking is working on my Android first before rolling it out across the whole house using the canary deployment.


## 2026-12-31 – Docker, Uptime Kuma & ntfy Alerts
- Installed Docker Engine via the official `get.docker.com` script and added user to the `docker` group.
- Deployed **Uptime Kuma v2** (`louislam/uptime-kuma:2`) in Docker on port `3001` with persistent volume `uptime-kuma:/app/data` and `--restart=unless-stopped`.
- Created 4 monitors: **Plusnet Hub** (`192.168.1.254` Ping), **Internet** (`1.1.1.1` Ping), **Raspberry Pi** (`192.168.1.65` Ping), and **Pi-hole DNS** (`google.com` via `192.168.1.65`).
- Connected **ntfy** push notifications to my phone and verified real `Down` / `Up` alerts across all 4 monitors using Upside Down Mode.
- Fixed a quick image name typo during deploy (`louiselam` → `louislam`).

## 01/01/2027 – NetAlertX Setup
- Deployed NetAlertX in Docker on the Raspberry Pi 400 (`raspberrypi`).
- Set a dashboard password to lock down access.
- Checked name discovery plugins are active (`AVAHISCAN`/mDNS, `NBTSCAN`, `NSLOOKUP`, `DIGSCAN`).
- Tested `ntfy` notifications — alerts are working for new, connected, and disconnected devices.
- **Next step:** Review the baseline tomorrow, clear the "New devices" counter, and label any unknown devices.

## 01/01/2027 – Beszel Monitoring
- Deployed Beszel Hub and Agent in Docker on Raspberry Pi (`raspberrypi`).
- Set up admin authentication and configured dashboard password.
- Linked local Pi agent with host IP `127.0.0.1` and API port `45876`.
- Confirmed live CPU, RAM, and disk metrics are reporting properly in the dashboard.
- **Next step:** Investigate the high disk usage (`91%`) to see what is filling up the storage.
# Pi 400 SSD Upgrade & Backup

**Date:** 1 Jan 2027

**The Problem**
My 16GB SD card hit **91% full** (only 1.3GB left) from running Docker and OS updates.

**What I Used**
Instead of buying new kit, I reused an **ORICO 2-bay dock** (externally powered) and **two 256GB Ortial SSDs** I already had.

**What I Did**
1. Plugged the dock into the Pi 400 USB 3.0 port and unmounted the old Windows partitions on `sda`.
2. Installed `rpi-clone` and cloned the whole SD card over to `sda` (took about 8 mins).
3. Shut down, took out the SD card, and booted straight off the SSD.

**Result**
* **Before:** 15GB total / 91% full
* **After:** 234GB total / 6% full (210GB free)

**Next / Backup**
* Kept the **16GB SD card** safe as a ready-to-go spare backup.
* Kept the **second 256GB SSD** (`sdb`) free to set up for automated backups later.
# Automated SSD Backup & Cron Setup

**Date:** 1 Jan 2027

**Goal**
Use my second 256GB SSD (`sdb`) as a live, bootable backup of my main Pi 400 drive (`sda`) that updates itself every week.

**What I Did**
1. Ran `sudo umount /dev/sdb*` to clear the old mounts on `sdb`.
2. Cloned `sda` to `sdb` using `sudo rpi-clone sdb` (took **3 mins 25 secs** SSD-to-SSD).
3. Added a root `cron` job to sync changes silently every **Sunday at 3:00 AM**:
   ```text
   0 3 * * 0 /usr/local/sbin/rpi-clone sdb -q
# Fixing NetAlertX Notification Spam

**Date:** 1 Jan 2027

**The Problem**
My phone was getting flooded with NetAlertX notifications every 5 to 15 minutes. Every time a device with a randomized MAC address (like a phone or tablet) woke up and reconnected to the Wi-Fi, I got an "Events: Connected" alert.

**What I Did**
1. Opened the NetAlertX web dashboard and went to **Settings**.
2. Used the filter box to search for `INCLUDED_SECTIONS`.
3. Removed the `events` tag from **`NTFPRCS_INCLUDED_SECTIONS`**, leaving only `new_devices` and `down_devices`.
4. Unchecked **`NEWDEV_devAlertEvents`** so new devices don't turn event alerts back on automatically.
5. Hit **Save**.

**Result**
The repeat pings have stopped. I'll now only get alerted if something brand new joins the network or an important device goes offline.
# Homelab Housekeeping: NetAlertX & Backup Logging

**Date:** 2 Jan 2027

Did a quick 15-minute tidy-up on the Pi 400 and NetAlertX.

**What I Did**
1. **NetAlertX fixes:** Updated `REPORT_DASHBOARD_URL` to `http://192.168.1.65:20211` and set `TIMEZONE` to `Europe/London` so alerts have working links and the right time.
2. **Cleared the `fstab` hint:** Ran `sudo systemctl daemon-reload` so `systemd` picks up the new SSD drive IDs and stops showing that reminder.
3. **Backup log:** Updated my Sunday 3:00 AM `cron` job to write the date and time to `~/backup.log` when `rpi-clone` finishes cleanly:
   ```text
   0 3 * * 0 /usr/local/sbin/rpi-clone sdb -q && date >> /home/johnwilliams/backup.log
# Setting Up UFW Firewall on the Pi 400

**Date:** 2 Jan 2027

**Why I Did It**
My Plusnet Hub already blocks outside internet traffic, but I wanted to add a local firewall (`ufw`) directly on the Pi 400 for extra protection from other devices on the network.

**What I Did**
1. Installed `ufw` (`sudo apt install ufw -y`).
2. Set the default rules to block all incoming traffic and allow outgoing traffic.
3. Opened the three ports I actually need **before** turning the firewall on (so I didn't lock myself out):
   - `22/tcp` for SSH
   - `20211/tcp` for NetAlertX
   - `8090/tcp` for Beszel
4. Enabled `ufw` (`sudo ufw enable`) so it starts automatically on boot.
5. Checked `sudo ufw status numbered` to confirm the rules were active.

**Result**
The firewall is now up and running on startup, keeping the Pi locked down to just SSH, NetAlertX, and Beszel.
**Update (11:57 AM) — Fixed Blocked Pi-hole DNS**
Right after enabling `ufw`, Uptime-Kuma alerted that Pi-hole DNS was down (`queryA ETIMEOUT`). Because I only opened ports `22`, `20211`, and `8090`, the firewall blocked port `53`.

**Fix**
- Ran `sudo ufw allow 53 comment 'Pi-hole DNS'` to open TCP and UDP port `53` for DNS traffic.

**Result**
Verified with `sudo ufw status numbered` and waited for Uptime-Kuma to report Pi-hole DNS back up. Good real-world reminder to double-check DNS ports when turning on a firewall.
