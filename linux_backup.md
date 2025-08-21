Here’s a **detailed, step-by-step guide** to back up **specific folders from your Parrot OS PC to an Ubuntu server**, **weekly**, using **Restic** with **encryption and compression** built-in.

---

## ✅ Final Goal

> Weekly, automatic backup of selected folders from your **Parrot OS PC** to a **remote Ubuntu server**, using **Restic** over **SSH**, with **encryption** and **compression**, and keeping only the last 4 weekly snapshots.

---

# 🧱 STEP 1: Install Restic

### 🖥️ On Parrot OS (Your PC)

```bash
sudo apt update
sudo apt install restic
```

### 🖥️ On the Ubuntu Server

(only if you want to restore from the server directly — not required for backup)

```bash
sudo apt install restic
```

---

# 👤 STEP 2: Create a Backup User and Folders on Ubuntu Server

### On the Ubuntu **server**:

```bash
sudo adduser backupuser
```

> Choose a strong password and remember it.

Create a folder for this Parrot PC’s backups:

```bash
sudo mkdir -p /srv/backups/parrot
sudo chown -R backupuser:backupuser /srv/backups
```

---

# 🔐 STEP 3: Set Up SSH Key-Based Login

### On **Parrot PC**:

Generate SSH key (if you haven't already):

```bash
ssh-keygen -t ed25519
```

Press Enter to accept defaults (no passphrase recommended for automation).

Copy your public key to the server:

```bash
ssh-copy-id backupuser@<server_ip>
```

Test login:

```bash
ssh backupuser@<server_ip>
```

> You should be logged in without typing a password.

---

# 🗂️ STEP 4: Create the Restic Repository on Server

Back on the **Parrot PC**:

Set environment variables **temporarily**:

```bash
export RESTIC_REPOSITORY="sftp:backupuser@<server_ip>:/srv/backups/parrot"
export RESTIC_PASSWORD="YourStrongPassword"
```

Now **initialize** the repository:

```bash
restic init
```

Output should say:

> created restic repository …

✅ Now your remote repo is ready.

---

# 📁 STEP 5: Create Backup Script on Parrot

Create a script:

```bash
nano ~/backup.sh
```

Paste this (customize folder paths):

```bash
#!/bin/bash

# Load environment
export RESTIC_REPOSITORY="sftp:backupuser@<server_ip>:/srv/backups/parrot"
export RESTIC_PASSWORD="YourStrongPassword"

# Optional: path to exclusion rules
EXCLUDE_FILE="$HOME/.restic-excludes.txt"

# Run the backup – specify only the folders you want
restic backup \
    /home/user/Documents \
    /home/user/Pictures \
    /etc \
    --exclude-file="$EXCLUDE_FILE"

# Keep only last 4 weekly backups
restic forget --keep-weekly 4 --prune
```

Make it executable:

```bash
chmod +x ~/backup.sh
```

---

# 🚫 STEP 6: (Optional) Exclude Some Files or Folders

Create an exclude file:

```bash
nano ~/.restic-excludes.txt
```

Example content:

```
/home/user/Downloads
*.iso
*.mp4
```

---

# 🔐 STEP 7: Securely Store Your Restic Password

Instead of hardcoding the password, create an environment file:

```bash
nano ~/.restic-env
```

Paste this:

```bash
export RESTIC_REPOSITORY="sftp:backupuser@<server_ip>:/srv/backups/parrot"
export RESTIC_PASSWORD="YourStrongPassword"
```

Now modify your `backup.sh` script to load it:

```bash
#!/bin/bash
source $HOME/.restic-env

EXCLUDE_FILE="$HOME/.restic-excludes.txt"

restic backup \
    /home/user/Documents \
    /home/user/Pictures \
    /etc \
    --exclude-file="$EXCLUDE_FILE"

restic forget --keep-weekly 4 --prune
```

✅ Much cleaner and more secure.

---

# 🧪 STEP 8: Test the Backup

Run the script:

```bash
bash ~/backup.sh
```

Expected output:

* Snapshot creation message
* List of backed-up files
* Prune output (old snapshots deleted)

---

# 🗓️ STEP 9: Automate Weekly Backup

Edit your crontab:

```bash
crontab -e
```

Add this line:

```bash
0 3 * * 1 /home/user/backup.sh >> /var/log/restic-backup.log 2>&1
```

✅ This runs the backup **every Monday at 3 AM**.

---

# 🔁 STEP 10: Restore Example (When Needed)

If you ever want to restore:

```bash
source ~/.restic-env
restic snapshots  # See available backups

# Restore latest backup to a folder
restic restore latest --target ~/restored-files
```

---

## 🛡️ Bonus Tips

* **Verify backups** regularly:

  ```bash
  restic check
  ```
* **Monitor logs**:

  ```bash
  cat /var/log/restic-backup.log
  ```
* **Backup the Restic password** somewhere safe — you can’t restore without it!

---

## ✅ You're Done!

You now have:

* 🔒 Encrypted backups
* 📦 Compressed and incremental storage
* 📁 Selected folders only
* 🧹 Auto-pruned weekly snapshots
* 🕒 Fully automated weekly runs

---
