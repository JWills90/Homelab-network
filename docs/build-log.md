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
✅ Passwordless SSH login works from my phone to `johnwilliams@192.168.1.***`.
