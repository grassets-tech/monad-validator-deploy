# monad-validator-deploy

# Installation

## Requirements

:::warning

The below hardware requirements have been tested on bare metal servers. Cloud solutions are currently **not supported**.

:::

- CPU: 16 core CPU with 4.5 GHz+ base clock speed, e.g. AMD Ryzen 9950x, AMD Ryzen 7950x, AMD EPYC 4584PX, etc.
- Memory: 32 GB+ RAM
- Storage:
  - 2TB dedicated disk for TrieDB (Execution)
  - 500GB Disk for MonadBFT / OS
  - PCIe Gen4x4 NVME SSD or better for both
- Bandwidth:
  - 300 Mbit/s (Validators)
  - 100 Mbit/s (Full Nodes)

:::warning

Hard drive performance can vary dramatically by manufacturer. Below are results from internal testing:

**Ranked performance**

1. Samsung 980 / 990 Pro - PCIe 4.0, top class performance
1. Samsung PM9A1 - PCIe 4.0, pretty good performance and stable performance under load
1. Micron 7450 - PCIe 4.0, pretty good performance BUT has weird random slowdowns under a lot of load

**Known unreliable**

1. Nextorage SSDs - can become unresponsive under load due to overheating, requiring a system reboot.

:::

## Components

- `monad-bft` - Consensus client
- `monad-execution` - Execution client
- `monad-rpc` - RPC client
- `monad-mpt` - One-time execution for initializing the disk for TrieDB making the disk available for it. Not required when upgrading unless explicitly mentioned

## Prerequisites

- Ubuntu 24.04+ OS and Kernel >= 6.8 (see warning below)
- Disable HyperThreading or SMT via bios settings

:::warning

There is a known bug affecting Linux kernel versions `v6.8.0.56-generic` - `v6.8.0.59-generic` (inclusive) that causes Monad clients to hang in an uninterruptible sleep state, severely impacting node stability. We recommend `v6.8.0.60-generic` or higher.

:::

## Prepare the Node

:::info

Instructions below assume you are running from `root` user

:::

### Provision TrieDB Disk

Set the drive to be used for TrieDB and create a new partition table and a partition that spans the entire drive (the drive should be on a disk that has no filesystem mounted and no RAID)

```bash
TRIEDB_DRIVE=/dev/nvme1n1 # CHANGE THIS TO YOUR NVME DRIVE

parted $TRIEDB_DRIVE mklabel gpt
parted $TRIEDB_DRIVE mkpart triedb 0% 100%
```

Create a udev rule to set permissions and create a symlink for the partition

```bash
PARTUUID=$(lsblk -o PARTUUID $TRIEDB_DRIVE | tail -n 1)
echo "ENV{ID_PART_ENTRY_UUID}==\"$PARTUUID\", MODE=\"0666\", SYMLINK+=\"triedb\"" | tee /etc/udev/rules.d/99-triedb.rules
```

Trigger and reload udev rules

```bash
udevadm trigger
udevadm control --reload
```

Give permissions to the `/dev/triedb` drive

```
chmod a+rwx /dev/triedb
```

Define `TRIEDB_DRIVE`, enable 512 byte LBA if not enabled, create a new partition table and a partition that spans the entire drive. The TrieDB drive should be on a disk that has no filesystem mounted and no RAID configured.

```bash
TRIEDB_DRIVE=/dev/nvme1n1 # CHANGE THIS TO YOUR NVME DRIVE
```

Install nvme-cli which is used to check for 512 byte LBA.

```bash
apt-get install nvme-cli
```

Check if 512 byte LBA is enabled on `TRIEDB_DRIVE`.

```bash
nvme id-ns -H $TRIEDB_DRIVE | grep 'LBA Format' | grep 'in use'
```

This command should return the following expected output.

```bash
LBA Format  0 : Metadata Size: 0   bytes - Data Size: 512 bytes - Relative Performance: 0 Best (in use)
```

:::info

`Data Size` should be set to `512 bytes` and marked as `(in use)`. If that is **not** the case, then you will need to set the `TRIEDB_DRIVE` to use 512 byte LBA with the following command.

```bash
nvme format --lbaf=0 $TRIEDB_DRIVE
```

Verify that the configuration has been corrected.

```bash
nvme id-ns -H $TRIEDB_DRIVE | grep 'LBA Format' | grep 'in use'
```

:::

### Create Dedicated User

Create a non-privileged user named `monad` with a home directory and Bash shell.

```bash
useradd -m -s /bin/bash monad
```

Create config directories in `monad-bft` in `monad`'s home directory.

```bash
sudo -u monad bash -c "
mkdir -p /home/monad/monad-bft/config/ \
        /home/monad/monad-bft/ledger/ \
        /home/monad/monad-bft/config/forkpoint/ \
        /home/monad/monad-bft/config/validators/
"
```

:::info

**Configuration structure**

- `/home/monad/monad-bft/config/node.toml` - contains configurable consensus parameters, most notably the name of the node, typically `"full_<PROVIDER>-1"` and a list of upstream validators (denoted by SECP pubkey and DNS) who have been configured to republish blocks to your full node.
- `/home/monad/monad-bft/config/forkpoint/` - contains consensus quorum checkpoints (written every block) used for bootstrapping state
- `/home/monad/monad-bft/config/validators/` - contains the active and future validator sets and needs to be updated when changes to the validator set are staged
- `/home/monad/monad-bft/ledger/` - contains consensus (BFT) block headers and bodies, including the transactions

:::

### Add APT Repo

```
cat <<EOF > /etc/apt/sources.list.d/category-labs.sources
Types: deb
URIs: https://pkg.category.xyz/
Suites: noble
Components: main
Signed-By: /etc/apt/keyrings/category-labs.gpg
EOF
```

### Add APT Auth

```
cat <<EOF > /etc/apt/auth.conf.d/category-labs.conf
machine https://pkg.category.xyz/
EOF
```

### Add GPG Key

```
curl -fsSL https://pkg.category.xyz/keys/public-key.asc | gpg --dearmor -o /etc/apt/keyrings/category-labs.gpg
```

### Install Monad

```
apt update
apt install monad=0.12.0
```

### Configure UFW

Configure UFW to allow SSH inbound connections (remote access) and traffic to port 8000. The Monad consensus client uses both TCP and UDP. Also, allow access to port 8889 from Monad Foundation server (84.32.32.227) to scrape chain metrics.

**IMPORTANT: please block traffic to port 8080 (RPC port) from external access until the Mainnet public launch!**

```bash
# allow ssh connections
sudo ufw allow ssh
# allow p2p port
sudo ufw allow 8000
# allow MF Monitoring server to scrape chain metrics
sudo ufw allow from 84.32.32.227 proto tcp to any port 8889
# enable ufw
# default behavior: block all incoming traffic and enable all outgoing
sudo ufw enable
```

:::warning

**Hardware firewalls**

If using hardware firewalls, you may need to perform additional steps to open up port 8000 to UDP and TCP traffic and port 8889 to allow Monad Foundation to scrape chain metrics.
:::

## Setup the Node

```bash
# Create backup folder for BLS and SECP keys
mkdir -p /opt/monad/backup

# Make monad owner of the backup directory
chown -R monad:monad /opt/monad/backup
```

:::info
Instructions below assume you are running from `monad` user
:::

### Download a collection of chain related configuration files and scripts


- **Fullnode configuration:**
```bash
MF_BUCKET="https://bucket.monadinfra.com"
CONFIG_FOLDER="tmp/EYttZpzMAj543n0l6HQirXnwcHwBBY7gYb/config/mainnet"
curl -o /home/monad/.env $MF_BUCKET/$CONFIG_FOLDER/latest/env
curl -o /home/monad/monad-bft/config/node.toml $MF_BUCKET/$CONFIG_FOLDER/latest/full-node-node.toml
curl -o /home/monad/monad-bft/config/validators/validators.toml $MF_BUCKET/validators/mainnet/validators.toml
```

- **Validator configuration:**
```bash
MF_BUCKET="https://bucket.monadinfra.com"
CONFIG_FOLDER="tmp/EYttZpzMAj543n0l6HQirXnwcHwBBY7gYb/config/mainnet"
curl -o /home/monad/.env $MF_BUCKET/$CONFIG_FOLDER/latest/env
curl -o /home/monad/monad-bft/config/node.toml $MF_BUCKET/$CONFIG_FOLDER/latest/node.toml
curl -o /home/monad/monad-bft/config/validators/validators.toml $MF_BUCKET/validators/mainnet/validators.toml
```

### Update `/home/monad/.env`

In .env, type a strong password in `KEYSTORE_PASSWORD`. This password **should be wrapped in single quotes**, e.g. `KEYSTORE_PASSWORD='str0ngp@ssw0rd'` and is used for key encryption / decryption.

## Key Management

Validator nodes need two keystores to be generated in order for the node to run.

- BLS Key
- SECP Key

Generate encrypted BLS and SECP keys using the keystore binary:

```bash
# source the .env file which will load the KEYSTORE_PASSWORD
source /home/monad/.env

# Create the SECP key
monad-keystore create \
  --key-type secp \
  --keystore-path /home/monad/monad-bft/config/id-secp \
  --password "${KEYSTORE_PASSWORD}" > /opt/monad/backup/secp-backup

# Create the BLS key
monad-keystore create \
  --key-type bls \
  --keystore-path /home/monad/monad-bft/config/id-bls \
  --password "${KEYSTORE_PASSWORD}" > /opt/monad/backup/bls-backup
```

Keypairs will be generated and backups stored locally under `secp-backup` and `bls-backup`. **Please make sure keys are properly backed up.**

Save a single file backup of both keys:

```bash
# Create a backup of both keys in /home/monad
grep "public key" /opt/monad/backup/secp-backup /opt/monad/backup/bls-backup > /home/monad/pubkey-secp-bls
```

## Generate node info

If you have not previously completed generation of the sign-name-record process, please perform the following steps. The output is required for successful node.toml migration.

```bash
monad-sign-name-record \
  --address $(curl -s4 ifconfig.me):8000 \
  --keystore-path /home/monad/monad-bft/config/id-secp \
  --password "${KEYSTORE_PASSWORD}" \
  --self-record-seq-num 0
```

**Example Output:**

```
self_address = "<IP>:8000"
self_record_seq_num = 0
self_name_record_sig = "<HEX SIG>"
```

## Launch the Monad Stack

Full nodes can receive block proposals either directly from a validator that whitelists it, or via a raptorcast group. These different configurations are described [here](https://bucket.monadinfra.com/config/testnet/latest/full-node-node.toml).

The instructions displayed here are intended for the public full node configuration, where a full node joins the network by connecting to available upstream validators participating in secondary raptorcast. Joining in this configuration is permissionless.

Update the `node_name` field in `node.toml` to include your provider name and remove '#' from the variable. Note that if you are provisioning multiple nodes, _this name should be unique_. We recommend a naming scheme like `full_<PROVIDER>-1`, `full_<PROVIDER>-2`, etc.

```bash
# if not a validator, set to the burn address 0x0000000000000000000000000000000000000000
# if validator, set to rewards address
beneficiary = "0x<FUTURE_VALIDATOR_REWARDS_ADDRESS>" 

node_name = # "full_<INSERT_RPC_PROVIDER_NAME><OPTIONAL_SUFFIX>"

self_address = "<IP>:<PORT>" # self_address from monad-sign-name-record step
self_record_seq_num = 0 # self_record_seq_num from monad-sign-name-record step; should be 0 initially
self_name_record_sig = "<NAME_RECORD_SIG>" # self_record_seq_num from monad-sign-name-record step
```

Fetch the latest forkpoint (a new forkpoint is served every minute) and statesync the node to latest height.

```bash
MF_BUCKET=https://bucket.monadinfra.com
curl -sSL $MF_BUCKET/scripts/mainnet/download-forkpoint.sh | bash
```

The final directory structure should look similar to this:

```bash
/home/monad
/home/monad/.env
/home/monad/monad-bft/
/home/monad/monad-bft/config/
/home/monad/monad-bft/config/id-bls
/home/monad/monad-bft/config/id-secp
/home/monad/monad-bft/config/node.toml
/home/monad/monad-bft/config/validators/
/home/monad/monad-bft/config/validators/validators.toml
/home/monad/monad-bft/config/forkpoint/
/home/monad/monad-bft/config/forkpoint.toml
```

#### Initialize the database

```bash
systemctl start set-hugepages
systemctl start monad-mpt
```

Check `journalctl` to ensure that this worked correctly.

Below is an example of a successful outcome:

```bash
$ journalctl -u monad-mpt

# NOTE: output is "trimmed" for easier reading here
MPT database on storages:
          Capacity           Used      %  Path
           1.82 Tb        1.85 Gb  0.10%  "/dev/nvme1n1p1"
MPT database internal lists:
     Fast: 7 chunks with capacity 1.75 Gb used 1.60 Gb
     Slow: 1 chunks with capacity 256.00 Mb used 0.00 bytes
     Free: 7441 chunks with capacity 1.82 Tb used 0.00 bytes
MPT database has 281868 history, earliest is 0 latest is 281867.
     It has been configured to retain no more than 33554432.
     Latest voted is (281866, 281868).
     Latest finalized is 281865, latest verified is 281862, auto expire version >
```

#### Start the stack

:::info
Instructions below assume you are running from `root` user
:::

Run `systemctl` commands to start the node:

```bash
systemctl start monad-bft monad-execution monad-rpc
```

Verify the systemd services are running:

```bash
systemctl status monad-bft monad-execution monad-rpc

# Check logs for each service
journalctl -fu monad-bft
journalctl -fu monad-execution
journalctl -fu monad-rpc
```

:::info

**View available CLI arguments**

Execute the CLI `--help` command via the desired binary. Please note that these should not be changed arbitrarily as some configurations may result in unexpected behavior or crashes.

```
monad-rpc --help
```

:::

## OTEL Collector usage

### Install & Start OTEL Collector

```
curl -fsSL -o /tmp/otelcol_0.125.0_linux_amd64.deb https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.125.0/otelcol_0.125.0_linux_amd64.deb
dpkg -i /tmp/otelcol_0.125.0_linux_amd64.deb
cp /opt/monad/scripts/otel-config.yaml /etc/otelcol/config.yaml

systemctl start otelcol
```

In the latest systemd file, support was added for the OTEL collector. Through this, you will be able to see all the relevant Monad-specific metrics (available at `0.0.0.0:8889/metrics`).

## Soft reset

Typically required when node is (re-)joining the network and the node tip is close to the network tip.
When a soft reset is needed for the node, update the fork point and restart as follows.

1. SSH into the node as `monad` user
1. Stop the monad-related services
   ```bash
   systemctl stop monad-bft monad-execution monad-rpc
   ```
1. Fetch new `forkpoint.toml` and `validators.toml`.
   ```bash
   MF_BUCKET=https://bucket.monadinfra.com
   curl -sSL $MF_BUCKET/scripts/mainnet/download-forkpoint.sh | bash
   curl -o /home/monad/monad-bft/config/validators/validators.toml $MF_BUCKET/validators/mainnet/validators.toml
   ```
1. Start the monad-related services.

   ```bash
   systemctl start monad-bft monad-execution monad-rpc
   ```

1. Verify the systemd services are running:
   ```bash
   # Check logs for each service
   journalctl -fu monad-bft
   journalctl -fu monad-execution
   journalctl -fu monad-rpc
   ```

## Hard reset

This is the most invasive flavor of reset / restart and typically reserved for when the node tip is sufficiently far from the network tip that it won't be able to recover via [statesync](https://docs.monad.xyz/monad-arch/consensus/statesync) or [blocksync](https://docs.monad.xyz/monad-arch/consensus/blocksync).

1. SSH into the node as `monad` user.
1. Run `reset-workspace.sh` to ensure data is deleted.
   ```bash
   bash /opt/monad/scripts/reset-workspace.sh
   ```
1. Fetch new forkpoint with new validator info from the bucket.
   ```bash
   source /home/monad/.env
   MF_BUCKET=https://bucket.monadinfra.com
   curl -sSL $MF_BUCKET/scripts/mainnet/download-forkpoint.sh | bash
   curl -o /home/monad/monad-bft/config/validators/validators.toml $MF_BUCKET/validators/mainnet/validators.toml
   ```
1. Start all services
   ```bash
   systemctl start monad-mpt
   systemctl start monad-bft monad-execution monad-rpc
   ```
1. Verify the systemd services are running:
   ```bash
   # Check logs for each service
   journalctl -fu monad-bft
   journalctl -fu monad-execution
   journalctl -fu monad-rpc
   ```

## Debug checkpoint

:::warning

**Run the checkpoint tool first**

For expedited debugging, Category Labs has provided a "checkpoint" tool to help gather important log, host, OS and networking information. If a node crashes, please run the tool per directions below **before** soft or hard resetting. Either of those remediations can remove the local logs.

:::

### How to take a checkpoint

:::info
Instructions below assume you are running from `root` user
:::

1. Set your node name:
   ```bash
   export VALIDATOR_NAME="your-node-name"
   ```
1. Go to the `/home/monad` directory
1. Run the checkpoint tool:

   ```
   # NOTE: sudo is required unless the user you are running as is part of the systemd-journal group

   curl -sSL https://pub-b0d0d7272c994851b4c8af22a766f571.r2.dev/scripts/mainnet/debug-checkpoint.sh | sudo -E bash
   ```

1. This will do three things:
   1. Generate output to `stdout` that can be quickly copy and pasted into Slack/Discord/Email etc
   1. Generate an archived checkpoint tarball locally
   1. Upload the archive to an S3 bucket and provide a shareable link for further analysis

#### Options

- Generate the archive without uploading it to S3:
  ```bash
  curl -sSL -o debug-checkpoint.sh https://pub-b0d0d7272c994851b4c8af22a766f571.r2.dev/scripts/mainnet/debug-checkpoint.sh
  chmod +x debug-checkpoint.sh
  sudo ./debug-checkpoint.sh --no-upload
  ```
- Check the status of a previous upload:
  ```bash
  sudo ./debug-checkpoint.sh --check "mainnet/<YOUR NODE NAME>"
  ```
