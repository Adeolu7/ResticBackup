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

# 👤 STEP 2: Create a Backup User and Folders on Ubuntu Server, Fix Permissions

### On the Ubuntu **server**:

1. Create the backup user (if not already created):

```bash
sudo adduser backupuser
```

2. Create the backup folder and set ownership and permissions properly:

```bash
sudo mkdir -p /srv/backups/parrot
sudo chown -R backupuser:backupuser /srv/backups/parrot
sudo chmod 700 /srv/backups/parrot
```

> **Important:** The backup directory **must be owned by `backupuser` and have restricted permissions (`700`)**, so that SSH and restic can write into it without permission denied errors.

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

> You should be logged in **without typing a password**.

If you still get "permission denied" on `.ssh` folder or authorized\_keys file:

On the server:

```bash
sudo -i -u backupuser
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
exit
```

---

# 🗂️ STEP 4: Create the Restic Repository on Server

Back on the **Parrot PC**:

Set environment variables **temporarily**:

```bash
export RESTIC_REPOSITORY="sftp:backupuser@<server_ip>:/srv/backups/parrot"
export RESTIC_PASSWORD="YourStrongPassword"
```

Initialize the repository:

```bash
restic init
```

Expected output:

> created restic repository …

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

Modify your `backup.sh` to source it:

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

```cron
0 14 * * 6 /bin/bash /home/venom/backup.sh >> /home/venom/backup.log 2>&1
```


✅ This runs the backup **every Saturday at 2 PM**.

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

One of the best things about **restic backups** is that **you can restore your data to any machine** as long as you have:

* Access to the restic backup repository (on your server)
* The repository password (`RESTIC_PASSWORD`)

---

### How to restore your backup on a new PC:

---

## 1. Install restic on the new PC

On your new PC, install restic just like you did on your old one.

---

## 2. Set environment variables (pointing to your remote backup repository)

```bash
export RESTIC_PASSWORD="YourStrongPassword"
export RESTIC_REPOSITORY="sftp:backup@192.168.1.73:/var/trojan/parrot"
```

---

## 3. List snapshots available in the repository

To see what backups are available:

```bash
restic snapshots
```

---

## 4. Restore a snapshot

You can restore the latest snapshot or a specific one.

* To restore the latest snapshot **to the current directory**:

```bash
restic restore latest --target .
```

* Or restore to a specific folder (like your home folder):

```bash
restic restore latest --target /home/yourusername
```

---

## 5. (Optional) Restore specific files or folders

You can also restore specific files or directories from the snapshot.

---

### Important notes:

* Your SSH key for user `backup` must work so restic can access the repository.
* The restored files will have the permissions and timestamps preserved.
* If you want to restore **system files or configurations**, be cautious and make sure to verify before overwriting existing files.
* You can restore on any machine, even if it's different hardware or OS (as long as the files are compatible).

---


## ✅ You're Done!

You now have:

* 🔒 Encrypted backups
* 📦 Compressed and incremental storage
* 📁 Selected folders only
* 🧹 Auto-pruned weekly snapshots
* 🕒 Fully automated weekly runs

---
