# systemd-restic-tools

Small collection of practical Linux automation tools:

- **systemd-manager** — Create, list, and delete a bootable systemd unit from the command line.
- **restic-auto** — Run configured restic backups with logging and clear exit codes.

Both `restic-auto` and `systemd-manager` can be run together or separately.

## Requirements

- Python 3.8+ (for the systemd tool)
- `systemctl` (systemd)
- `restic` (for the backup script)
- A restic repository already initialized

## Installation

```bash
git clone https://github.com/trevorhoner/systemd-restic-tools.git
cd systemd-restic-tools
```

## Usage

### systemd-manager

`systemd-manager` (or `sdm.py`) is a Python tool that creates and manages systemd units for automating user-written bash scripts on boot.

- Beginners get a guided, step-by-step process that produces a working user or system-wide unit.
- Experienced users can generate units much faster than writing them by hand.

#### Create New Unit

```bash
python sdm.py -n
```

Interactive step-by-step process to automate a bash script with either a user or system-wide systemd unit.

#### Create New System Unit

```bash
python sdm.py -ns
# or
python sdm.py -ns your_service.service
```

Creates a system-wide systemd unit and starts/saves it to the directory you choose.

#### Create New User Unit

```bash
python sdm.py -nu
# or
python sdm.py -nu your_service.service
```

Creates a user systemd unit and starts/saves it to the directory you choose.

#### Create New System Unit and Enable

```bash
python sdm.py -nys
# or
python sdm.py -nys your_service.service
```

Creates a system-wide systemd unit and immediately enables it.

#### Create New User Unit and Enable

```bash
python sdm.py -nyu
# or
python sdm.py -nyu your_service.service
```

Creates a user systemd unit and immediately enables it.

#### List All Units Created by This Tool

```bash
python sdm.py -l
```

Lists all unit files created with `sdm.py`, showing the name, type (system/user), and the directory where the unit file is saved.

#### Delete a Unit

```bash
python sdm.py -d
```

Lists and numbers all units created with `sdm.py`. Enter the corresponding number to deactivate and delete the unit.

#### Delete and Deactivate a Specific Unit

```bash
python sdm.py -dy your_service.service
```

Deactivates and deletes the specified systemd unit that was created with `sdm.py`.

---

### restic-auto

`restic-auto` (or `restic-auto.sh`) is a simple bash script that automates backing up your files with restic to both an external drive and cloud storage.

#### 1. Create a restic repository

Before using the script you must have a repository to back up to. Initialize your repository (or repositories) with restic on your external drive and/or cloud storage.

#### 2. Create a passfile

Create a file named `.restic-passphrase` in the root of your home folder. It should contain the password for your restic repositories.

> **Note:** This script is set up to handle only one password.

**Security tip:** Set restrictive permissions on the file:
```bash
chmod 600 ~/.restic-passphrase
```

#### 3. Change settings

Edit the configuration section at the top of `restic-auto.sh`:

```bash
# ─── User-Settings ────────────────────────────────────────────────
PASSFILE="$HOME/.restic-passphrase"
BACKUP_SOURCE="$HOME/"
TAGS="--tag home-folder --tag $(date +%Y-%m)"

# External-Drive Repo
EXTERNAL_REPO="/path/to/your/external/repo/"
EXTERNAL_LOG="$HOME/.log/restic-external.log"
EXTERNAL_EXCLUDES=(
    "$HOME/.*"
    "$HOME/backups"
    "$HOME/Downloads"
)

# Cloud-Storage Repo
CLOUD_REPO="example@example.rsync.net:restic"
CLOUD_LOG="$HOME/.log/restic-cloud.log"
CLOUD_EXCLUDES=(
    "$HOME/.*"
    "$HOME/Downloads"
    "$HOME/Games"
)
```

**What each setting does:**

- `PASSFILE` — Path to your restic password file.
- `BACKUP_SOURCE` — Directory you want to back up.
- `TAGS` — Tags applied to each restic backup (includes a monthly date tag by default).
- `EXTERNAL_REPO` / `CLOUD_REPO` — Paths to your restic repositories.
- `EXTERNAL_LOG` / `CLOUD_LOG` — Where log files are stored.
- `EXTERNAL_EXCLUDES` / `CLOUD_EXCLUDES` — Paths or patterns to exclude from each backup.

---

## License

[GNU Affero General Public License v3.0](LICENSE)
