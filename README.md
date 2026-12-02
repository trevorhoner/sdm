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
cd systemd-restic-tools```

## Usage

### systemd-manager
To create a new systemd unit using `sdm.py`, you have the following options:

Systemd-manager or `sdm.py` is a Python application that creates and manages 
systemd units for automating user-written bash-scripts upon boot.

If you're a beginner to systemd, it will guide you step-by-step to produce a working
user or system-wide systemd unit. 

For the rest of systemd users, `sdm.py` is a handy way to produce systemd units faster than 
typing manually.

- **Create New Unit**
`python sdm.py -n`

A step by step process to automate a bash script by either a user or system-wide
systemd unit file.

- **Create New System Unit**
`python sdm.py -ns` or `python sdm.py -ns your_service.service`

Will create a system-wide systemd unit file and will start/save the service to the directory you choose.

- **Create New User Unit**
`python sdm.py -nu` or `python sdm.py -nu your_service.service`

Will create a user systemd unit file and will start/save the service to the directory you choose.

- **Create New System Unit and enable**
`python sdm.py -nys` or `python sdm.py -nys your_service.service`

Will create a system-wide systemd unit file and will immediately enable the service.

- **Create New User Unit and enable**
`python sdm.py -nyu` or `python sdm.py -nyu your_service.service`

Will create a user systemd unit file and will immediately enable the service.

- **List all systemd unit files**
`python sdm.py -l`

This command will list all system unit files you've created with `sdm.py`.
It will specify the name, type (system/user), and directory the unit file is saved to.

- **Delete systemd unit**
`python sdm.py -d`

Will list and number all systemd unit files created with `sdm.py`.
Simply type the corresponding number to the unit file you want to delete, and `sdm.py`
will automatically deactivate and delete the unit file for you.

- **Delete and deactivate**
`python sdm.py -dy your_service.service`

`sdm.py` will deactivate and delete the systemd unit made with `sdm.py`.

### restic-auto

**restic-auto** or `restic-auto.sh` is a simple bash script that automates backing up your files 
with restic to both an external drive and cloud storage.

1. **Create a restic repository**

Before you use the script, you must have a repository to backup to.
First create and intialize your repositories with restic on your external drive
and/or cloud storage.

2. **Create a passfile**

Create a file named `.restic-passphrase` and store it on the root of your home folder.
This file should contain your restic password to your repositories. This script is setupto handle only 1 password, so be advised.

3. **Change settings**

```bash # ─── User-Settings ────────────────────────────────────────────────
PASSFILE="$HOME/.restic-passphrase"
BACKUP_SOURCE="$HOME/"
TAGS="--tag home-folder --tag $(date +%Y-%m)"

#External-Drive Repo
EXTERNAL_REPO="/path/to/your/external/repo/"
EXTERNAL_LOG="$HOME/.log/restic-external.log"
EXTERNAL_EXCLUDES=(
    "$HOME/.*"
    "$HOME/backups"
    "$HOME/Downloads"
)

#Cloud-Storage Repo
CLOUD_REPO="example@example.rsync.net:restic"
CLOUD_LOG="$HOME/.log/restic-cloud.log"
CLOUD_EXCLUDES=(
    "$HOME/.*"
    "$HOME/Downloads"
    "$HOME/Games"
)```

Each line should be self-explanatory. 

- `PASSFILE` is the target path to your restic password.
- `BACKUP_SOURCE` is the directory you want to backup with restic.
- `TAGS` should be how you want to label each of your restic backups.
- `EXTERNAL_REPO` and `CLOUD_REPO` are the target paths to your restic repositories.
- `EXTERNAL_LOG` and `CLOUD_LOG` are the where your log files will be stored in case of error.
- `EXTERNAL_EXCLUDES` and `CLOUD_EXCLUDES` are directories to be excluded from backing up with restic.

