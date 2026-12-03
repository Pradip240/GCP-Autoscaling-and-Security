# GCP-Autoscaling-and-Security

Academic project: cloud bursting from a local VM to Google Cloud. A cron job on a local VirtualBox VM checks the VM's CPU every minute. When average CPU goes above 75%, it creates a Compute Engine VM from an instance template, and that VM's startup script deploys the FastAPI app in this repository. A lock file stops a second VM from being created for 10 minutes. The local VM's logs can be shipped to Google Cloud Logging with Fluent Bit.

```
local VirtualBox VM (Ubuntu Server 20.04)
  cron, every minute -> autoscale-trigger.sh
    CPU (mpstat) > 75% -> gcloud compute instances create burst-vm-<timestamp>
                          from instance template autoscale-app-template (asia-south1-a)
                          -> startup.sh -> FastAPI app (main.py) on port 8080
  Fluent Bit -> Google Cloud Logging (setup-gcp-metrics.sh)
```

## Files

| File | Purpose |
|---|---|
| `main.py` | FastAPI app: `/` (returns the hostname), `/health`, `/cpu` (a CPU-heavy loop for load tests) |
| `startup.sh` | Startup script for the instance template: installs Python, clones this repository and runs the app as a systemd service on port 8080 |
| `autoscale-trigger.sh` | Runs on the local VM: reads CPU with `mpstat` and creates a VM from the template when CPU is above 75%, with a 10-minute lock |
| `load_test.py` | Sends 10 requests per second to `/cpu` for 120 seconds to push CPU over the threshold |
| `setup-gcp-metrics.sh` | Installs Fluent Bit and ships syslog and a script log to Google Cloud Logging |
| `requirements.txt` | Python dependencies |

## Security setup

- A dedicated service account, `local-autoscale-bot`, with only the Compute Admin and Service Account User roles.
- The local VM authenticates with that account's JSON key. The key stays on the VM and is not in this repository.
- IPv6 is disabled on the local VM.

## Setup

### 1. Local VM

Install VirtualBox on the Linux host:
```bash
sudo apt update
sudo apt install virtualbox
```

Download Ubuntu Server 20.04.6 (live server, amd64) from the official mirror: https://releases.ubuntu.com/20.04/

Create a VM from that image with 4096 MB memory, 2 CPUs, EFI enabled and a 50 GB disk. Set the network adapter to bridged mode so the host can reach the VM.

Install and start the OpenSSH server:
```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

Disable IPv6. Add these lines at the bottom of `/etc/sysctl.conf`:
```bash
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```
Apply them immediately:
```bash
sudo sysctl -p
```

### 2. Google Cloud

1. Create the service account `local-autoscale-bot` and grant it the Compute Admin and Service Account User roles on the project.
2. Download its JSON key, rename it to `autoscale-key.json` and copy it to the local VM. Do not commit it.
3. Create the instance template `autoscale-app-template`: tick Allow HTTP traffic and Allow HTTPS traffic, and add `startup.sh` as its startup script.

### 3. Tools on the local VM

```bash
sudo apt update
sudo apt install -y sysstat curl git apt-transport-https ca-certificates gnupg
git clone https://github.com/Pradip240/GCP-Autoscaling-and-Security.git
```

Install the Google Cloud CLI:
```bash
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] http://packages.cloud.google.com/apt cloud-sdk main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
sudo apt update
sudo apt install -y google-cloud-sdk
```

Authenticate with the service account:
```bash
gcloud auth activate-service-account --key-file=/home/pradip/autoscale-key.json
```
If your paths differ, update `KEY_FILE` and `PROJECT_ID` at the top of `autoscale-trigger.sh`.

### 4. Schedule the trigger

Open the crontab editor with `crontab -e` and add this line to run the check every minute:
```bash
* * * * * /home/pradip/GCP-Autoscaling-and-Security/autoscale-trigger.sh >> /home/pradip/autoscale.log 2>&1
```

### 5. Test

Run the app on the local VM, then load it:
```bash
cd GCP-Autoscaling-and-Security
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8080 &
python3 load_test.py
```
When CPU passes 75%, the next cron run creates a `burst-vm-<timestamp>` instance. Follow it in `~/autoscale.log`.

### 6. Optional: logs to Cloud Logging

Set `SA_KEY_PATH` and `CUSTOM_SCRIPT_LOG` at the top of `setup-gcp-metrics.sh`, then run it. Logs appear in Google Cloud Console under Logging, Logs Explorer.
