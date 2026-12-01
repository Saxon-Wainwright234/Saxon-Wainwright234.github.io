# CYB 3353 Project 2: Self-Hosted Forgejo with Docker Compose

> **The big idea**
> Project 2: self-host **Forgejo** with Docker Compose on a Proxmox VM.

---

## Step 1. Snapshot

- Proxmox > VM > Snapshots > Take Snapshot, named `pre-docker`, before installing Docker.
- Screenshot of the Snapshot tab

![Pasted image 20261130222925](images/pasted-image-20261130222925.png)

## Step 2. VM networking and SSH

VM hostname/user: `sfw2894`. `ens18` had no IPv4 address (`ip -brief addr`) and `networkctl` showed it as `degraded (configuring)`, so I set a static address in netplan.

`/etc/netplan/00-installer-config.yaml`:

```yaml
network:
  ethernets:
    ens18:
      addresses:
        - 10.30.71.150/24
      gateway4: 10.30.71.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 1.1.1.1
        search: []
  version: 2
```

```bash
sudo netplan apply   # apply the static IP (previous notes "5 - Networking in Linux"
ip -brief addr       # check ens18 has 10.30.71.150/24
```

### Key-based SSH login

On my own computer:
[SSH-key based login](https://www.ssh.com/academy/ssh/keygen)

```bash
ssh-keygen -t ed25519 -C "ForgeJo-vm"   # make the key pair
ssh-copy-id sfw2894@10.30.71.150        # put the public key on the VM
```

On the VM:

```bash
sudo vim /etc/ssh/sshd_config   # set PasswordAuthentication no
sudo sshd -t                    # check the config for errors
sudo systemctl reload ssh       # apply it
```

> **Problems and fixes**
> - Ubuntu's `50-cloud-init.conf` can override `PasswordAuthentication`, so check the real setting with `sudo sshd -T | grep -i passwordauthentication`.

- Evidence: refused password login (`ssh -o PubkeyAuthentication=no sfw2894@10.30.71.150` gives `Permission denied (publickey)`).

![Pasted image 20261130224014](images/pasted-image-20261130224014.png)

## Step 3. Docker Engine

Source: [docker install](https://docs.docker.com/engine/install/ubuntu/) 

The VM runs **Ubuntu 20.04.6 LTS (focal)**. I followed Docker's official apt repo instructions, not `docker.io` and not the snap.

```bash
# remove any conflicting packages (none were installed)
`sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)`

sudo apt update # Update before hand
sudo apt install ca-certificates curl # install the certification
sudo install -m 0755 -d /etc/apt/keyrings # installs the key ring
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc # Downloads the gpg and key rings
sudo chmod a+r /etc/apt/keyrings/docker.asc # Gives read access
```

Add Docker's repo (this is the `.sources` format from Docker's docs):

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Installed: Docker Engine 28.1.1, containerd.io 1.7.27, Compose plugin v2.35.1.

### Checks

```bash
sudo systemctl status docker    # active (running) and enabled
sudo docker run hello-world     # prints "Hello from Docker!"
docker compose version          # Docker Compose version v2.35.1
```

### Docker group

```bash
sudo usermod -aG docker $USER   # let my user run docker without sudo
```

I had to log out and back in (`exit`, then `ssh` again) before it worked. Then the Forgejo image pulled:

```bash
docker pull codeberg.org/forgejo/forgejo:15
```

> **Problems and fixes**
> - `apt update` errors with `The repository 'file:/cdrom focal Release' no longer has a Release file`. It's a leftover install-media entry in the apt sources. The other repos still updated.
> - `docker pull` gave `permission denied while trying to connect to the Docker daemon socket`. My user wasn't in the `docker` group. Running `usermod -aG docker $USER` wasn't enough on its own, and `docker pull` still failed until I logged out and reconnected.
> - Typing `sudo tee ...` and `sudo docker run hello-world` with a stray `\` at the end of the line waited for more input, so I pressed Ctrl+C and retyped them.

- Evidence: screenshot of `docker compose ps` once Forgejo is up.
[ForgeJo installation process](https://forgejo.org/docs/latest/admin/installation/docker/) 

## Step 4. Forgejo `compose.yaml`

```yaml
networks:
  forgejo:
    external: false

services:
  server:
    image: codeberg.org/forgejo/forgejo:15
    container_name: forgejo
    environment:
      - USER_UID=1000
      - USER_GID=1000
    restart: unless-stopped
    networks:
      - forgejo
    volumes:
      - ./forgejo:/data
      - /etc/localtime:/etc/localtime:ro
    ports:
      - '3000:3000' 
```

### Step 4.1 Proof that service is up and running

![Pasted image 20261130210906](images/pasted-image-20261130210906.png)

### Step 4.2 Proof the app in a browser with username

![Pasted image 20261130211157](images/pasted-image-20261130211157.png)

### Step 4.3 Proof of sshd_config change

![Pasted image 20261130212552](images/pasted-image-20261130212552.png)

### Step 4.4 Proof of running after reboot

![Pasted image 20261130223404](images/pasted-image-20261130223404.png)

## Step 5. Secure the VM

### Step 5.1 Firewall (ufw)

Only SSH (22) and Forgejo's web UI (3000) should be reachable. Allow SSH **before** turning ufw on, or the SSH session gets cut off.

```bash
sudo ufw default deny incoming    # block everything coming in unless a rule allows it
sudo ufw default allow outgoing   # let the VM reach the internet (apt, image pulls)
sudo ufw allow OpenSSH            # keep SSH (port 22) open
sudo ufw allow 3000/tcp           # Forgejo web UI
sudo ufw enable                   # turn the firewall on (answer y)
sudo ufw status verbose           # show the defaults and rules
```

Docker writes its own iptables rules for published ports, so a port in `compose.yaml`'s `ports:` is reachable even if ufw has no rule for it. That's why only the app's port should be published.

Sources: [Ubuntu ufw docs](https://documentation.ubuntu.com/server/how-to/security/firewalls/), [Docker: packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
Along with my own notes "5 - Networking in Linux"

### Step 5.2 Evidence: output of `sudo ufw status`.

![Pasted image 20261130212810](images/pasted-image-20261130212810.png)

### Step 5.3 Automatic updates (unattended-upgrades)

Ubuntu installs security updates on its own with `unattended-upgrades`, which was already installed and running on this VM. These steps check that it's turned on and working.

**1. Check that automatic updates are turned on.**
`cat /etc/apt/apt.conf.d/20auto-upgrades`
Check that both values set to "1":

```log
   APT::Periodic::Update-Package-Lists "1";
   APT::Periodic::Unattended-Upgrade "1";
``` 

That means: refresh the package lists daily and install updates daily.

![Pasted image 20261130214558](images/pasted-image-20261130214558.png)

**2. Check that the service is running.**

```bash
systemctl status unattended-upgrades.service   
# loaded, enabled, active (running)
```

It shows `enabled` (starts at boot) and `active (running)` since 2026-11-16.

![Pasted image 20261130214724](images/pasted-image-20261130214724.png)

**3. Do a test run without installing anything.**

```bash
sudo unattended-upgrade --dry-run -d   # --dry-run: only simulate; -d: print debug details
```

**4. Read the log to see what the run found.**

```bash
sudo tail /var/log/unattended-upgrades/unattended-upgrades.log   # last 10 lines of the log
```

The run on 2026-12-01 ended with `No packages found that can be upgraded unattended and no pending auto-removals`, so the system was already up to date. It skipped `ubuntu-pro-client` because that package isn't on the allowed list.

![Pasted image 20261130215020](images/pasted-image-20261130215020.png)

Source: [Ubuntu Server docs: automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)

## Step 6. Backups

### Step 6.1 backup made

![Pasted image 20261130215849](images/pasted-image-20261130215849.png)

### Step 6.2 Backup script

Saved on the VM as `~/forgejo/backup.sh`. It stops Forgejo, tars the data folder (`./forgejo`, from the `./forgejo:/data` mount) into `~/backups`, starts Forgejo again, and keeps only the 7 newest archives.

```bash
#!/usr/bin/env bash
# Back up Forgejo's data: stop the app, tar the data folder, start the app,
# keep only the 7 newest archives.
set -euo pipefail                       # stop on any error, unset variable, or failed pipe

APP_DIR="/home/sfw2894/forgejo"         # folder that holds compose.yaml
DATA_DIR="forgejo"                      # data folder inside APP_DIR (from ./forgejo:/data)
BACKUP_DIR="/home/sfw2894/backups"      # where archives go
KEEP=7                                  # how many archives to keep

# Prerequisites: must run as root
# and the compose file and data folder must exist.
if [[ $EUID -ne 0 ]]; then
  echo "Run with sudo: sudo $0" >&2
  exit 1
fi
[[ -f "$APP_DIR/compose.yaml" ]]      || { echo "No compose.yaml in $APP_DIR" >&2; exit 1; }
[[ -d "$APP_DIR/$DATA_DIR" ]]         || { echo "No data folder $APP_DIR/$DATA_DIR" >&2; exit 1; }
mkdir -p "$BACKUP_DIR"                
# create the backup folder if it isn't there

ARCHIVE="$BACKUP_DIR/forgejo-$(date +%Y-%m-%d_%H-%M-%S).tar.gz"   # timestamped name so we can retore the proper one

cd "$APP_DIR"

# Always start the app again, even if tar fails partway through. This actually gave me issues as youll see later
trap 'docker compose start' EXIT

echo "Stopping Forgejo..."
docker compose stop                   
# stop so the SQLite database isn't mid-write

echo "Creating $ARCHIVE..."
tar -czf "$ARCHIVE" -C "$APP_DIR" "$DATA_DIR"   
# -C: store paths relative to APP_DIR

echo "Starting Forgejo..."
docker compose start
trap - EXIT                           
# app is back up, so cancel the safety net

# list archives newest first, skip the first 7, delete the rest.
ls -1t "$BACKUP_DIR"/forgejo-*.tar.gz | tail -n +$((KEEP + 1)) | xargs -r rm --

echo "Done. Archives now in $BACKUP_DIR:"
ls -lh "$BACKUP_DIR"
```

How it works:

- `set -euo pipefail` stops the script at the first error instead of carrying on. because we don't want to allow for partial completion
- `trap 'docker compose start' EXIT` restarts Forgejo even if `tar` fails; `trap - EXIT` cancels it after a normal start.
- `docker compose stop` (not `down`) stops the container without deleting it, so the SQLite database isn't being written while it's copied.
- `tar -C` stores the files as `forgejo/...`, so a restore is just extracting into `~/forgejo`.
- `ls -1t` lists newest first, `tail -n +8` skips the 7 newest, and `xargs -r rm` deletes the rest (`-r` does nothing if there's nothing left).

### Step 6.3 Run it

```bash
chmod +x ~/forgejo/backup.sh   # make the script executable
sudo ~/forgejo/backup.sh       # first backup
sudo ~/forgejo/backup.sh       # second backup (must run at least twice)
ls -lh ~/backups               # list the archives
```

Sources: [Docker: docker compose stop](https://docs.docker.com/reference/cli/docker/compose/stop/), [GNU tar manual](https://www.gnu.org/software/tar/manual/tar.html), [Bash manual: trap](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html#index-trap)

### Step 6.4 Proof of backup scrip with backups(updated photo)

![Pasted image 20261130222309](images/pasted-image-20261130222309.png)

## Step 7. Restore drill

### Step 7.1 Evidence of file before restore

![Pasted image 20261130220037](images/pasted-image-20261130220037.png)

### Step 7.2 Evidence of backup created(updated photo)

![Pasted image 20261130222427](images/pasted-image-20261130222427.png)

### Step 7.3 Evidence of all data removed

![Pasted image 20261130220401](images/pasted-image-20261130220401.png)

### Step 7.4 Code for restore script

- Thought it might be fun to make a proper script for this and honestly once I finished the other one this one was significantly easier tbh 

```Shell
#!/usr/bin/env bash
# Restore Forgejo's data from a backup archive.
# Usage: sudo ./restore.sh                 (restores the newest archive)
#        sudo ./restore.sh <archive.tar.gz> (restores a specific one)
set -euo pipefail                       # stop on any error, unset variable, or failed pipe

APP_DIR="/home/sfw2894/forgejo"         # folder that holds compose.yaml
DATA_DIR="forgejo"                      # data folder inside APP_DIR (from ./forgejo:/data)
BACKUP_DIR="/home/sfw2894/backups"      # where backup.sh puts archives

# Prerequisites: root, compose file present and tjat requries root access
if [[ $EUID -ne 0 ]]; then
  echo "Run with sudo: sudo $0" >&2
  exit 1
fi
[[ -f "$APP_DIR/compose.yaml" ]] || { echo "No compose.yaml in $APP_DIR" >&2; exit 1; }

# Pick the archive: the one given, or else the newest in BACKUP_DIR
ARCHIVE="${1:-$(ls -1t "$BACKUP_DIR"/forgejo-*.tar.gz 2>/dev/null | head -1)}"
[[ -n "$ARCHIVE" && -f "$ARCHIVE" ]] || { echo "No archive found" >&2; exit 1; }
echo "Restoring from: $ARCHIVE"

# Make sure the archive is readable before touching anything this was intially a problem that I had to add
tar -tzf "$ARCHIVE" > /dev/null || { echo "Archive is damaged/unreadable" >&2; exit 1; }

cd "$APP_DIR"

echo "Stopping Forgejo..."
docker compose stop

# If data still exists, move it aside instead of deleting it
# This just ensures that if last backup wasn't recent and there isn't a need to restore we dont just delete all the data 
if [[ -e "$DATA_DIR" ]]; then
  OLD="$DATA_DIR.old-$(date +%Y-%m-%d_%H-%M-%S)"
  echo "Moving current data to $APP_DIR/$OLD"
  mv "$DATA_DIR" "$OLD"
fi

echo "Extracting archive..."
tar -xzf "$ARCHIVE" -C "$APP_DIR"       # recreates APP_DIR/forgejo with original owners

[[ -d "$DATA_DIR" ]] || { echo "Restore failed: $DATA_DIR not created" >&2; exit 1; }
# I was able to test this on my own computer thankfully
echo "Starting Forgejo..."
docker compose start
docker compose ps
echo "Done. *Fingers Crossed*
```

### Step 7.5 Evidence of restore script completing successfully

![Pasted image 20261130221808](images/pasted-image-20261130221808.png)

### Step 7.6 Evidence of file back after restore

![Pasted image 20261130224243](images/pasted-image-20261130224243.png)

## Section 8: Large errors and problems

- This error took a while to figure out.

### Problem and fix: error 500 after the restore drill

> **What happened**
> After running `restore.sh`, Forgejo gave **500 Internal Server Error** in the browser, even though the script finished without errors.

**Problems**

- Right after the script ran `docker compose stop` and `docker compose start`, `docker compose ps` still said `Up 2 weeks`. A restarted container would say `Up X seconds`.
- `docker compose stop` printed nothing, when it normally prints `Container forgejo  Stopped`.
- `docker compose down` only printed `! Network forgejo_forgejo  Resource is still in use` and left the container running.

**Cause:** `stop`, `start` and `down` only act on the services named in `compose.yaml` (Didn't realize that was such a problem). The running container belonged to the same Compose project but didn't match a service in the current file (it was an "orphan"), so those commands skipped it. `docker compose ps` still listed it because it lists everything in the project. Since the container was never stopped, deleting `~/forgejo/forgejo` in the drill removed the folder out from under the running app. The restore then made a **new** folder at the same path, but the old container kept using the deleted one, so Forgejo couldn't find its database and returned 500.

**Fix:**

```bash
cd ~/forgejo
docker compose config --services             # list the service names in compose.yaml
docker compose config | grep -A4 volumes     # check the data folder is ./forgejo:/data
docker compose down --remove-orphans         # remove the old container too (data folder is kept)
docker compose up -d                         # create a new container that mounts the restored folder
docker compose ps                            # now "Up X seconds"
```

After this, the `restore-test` repo was back in the browser.

**Follow-up:** backups taken before this fix were made while Forgejo was still running, since `stop` never stopped it, so new backups should be taken.

**Sources:**

- [docker compose down](https://docs.docker.com/reference/cli/docker/compose/down/): `--remove-orphans` removes "containers for services not defined in the Compose file".
- [docker compose stop](https://docs.docker.com/reference/cli/docker/compose/stop/): stops containers without removing them.
- [docker compose up](https://docs.docker.com/reference/cli/docker/compose/up/): `up` also has `--remove-orphans`.
- [docker compose config](https://docs.docker.com/reference/cli/docker/compose/config/): `--services` prints the service names.
- [Specify a project name](https://docs.docker.com/compose/how-tos/project-name/): by default the project name comes from the folder that holds the compose file, which is why the old container still counted as part of this project.
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/): a bind mount uses a folder on the host, here `~/forgejo/forgejo`.

**What I had to search for to solve it:**

- `docker compose down "Resource is still in use" network`
- `docker compose stop does nothing container still running`
- `docker compose orphan containers remove-orphans`
- `forgejo 500 internal server error after restore`
