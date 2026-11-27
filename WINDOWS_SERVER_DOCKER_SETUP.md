# Odoo 19 + OCA Payroll on Windows Server (Hyper-V Ubuntu 24.04 + Docker)

## Step 1 — Check & Enable Hyper-V (Windows PowerShell as Admin)

> `Virtualization: Enabled` in Task Manager only confirms BIOS VT-x/AMD-V is enabled—not that the Hyper-V role is installed.

1. Open PowerShell as Administrator: Right-click **Start** → **Windows PowerShell (Admin)** (or **Terminal (Admin)**). *(Title bar displays `Administrator: Windows PowerShell`.)*
2. Check if the Hyper-V role is installed:
   ```powershell
   Get-WindowsFeature -Name Hyper-V
   ```
   - `Install State`: `Installed` = already enabled; `Available` = not installed yet.
3. If `Installed`, confirm the Hyper-V service is running (`Status` = `Running`):
   ```powershell
   Get-Service vmms
   ```
4. If `Available` (not installed yet), install Hyper-V and restart:
   ```powershell
   Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
   ```

---

## Step 2 — Create External Virtual Switch (Windows PowerShell as Admin)

1. Find your active adapter `Name`:
   ```powershell
   Get-NetAdapter | Where-Object Status -eq "Up"
   ```
2. If more than one adapter shows `Up`, check which one has your server's LAN IP:
   ```powershell
   Get-NetIPAddress -AddressFamily IPv4 | Where-Object IPAddress -ne "127.0.0.1" | Format-Table InterfaceAlias, IPAddress
   ```
   Use the `InterfaceAlias` (same as adapter `Name`) that matches the server's LAN IP.
3. Create the switch (replace `"Ethernet"` with that `InterfaceAlias` / `Name`):
   ```powershell
   New-VMSwitch -Name "ExternalSwitch" -NetAdapterName "Ethernet" -AllowManagementOS $true
   ```

---

## Step 3 — Download Ubuntu 24.04 LTS ISO & Create VM (Windows PowerShell as Admin)

```powershell
New-Item -ItemType Directory -Force -Path D:\ISOs | Out-Null
Invoke-WebRequest -Uri "https://releases.ubuntu.com/24.04/ubuntu-24.04.3-live-server-amd64.iso" -OutFile "D:\ISOs\ubuntu-24.04-live-server-amd64.iso"
```

```powershell
$VMName = "Odoo19-Docker"
$VMPath = "D:\HyperV\$VMName"
$ISOPath = "D:\ISOs\ubuntu-24.04-live-server-amd64.iso"

New-Item -ItemType Directory -Force -Path $VMPath | Out-Null

New-VM -Name $VMName -MemoryStartupBytes 8GB -Generation 2 -Path $VMPath -SwitchName "ExternalSwitch"
New-VHD -Path "$VMPath\$VMName.vhdx" -SizeBytes 100GB -Dynamic
Add-VMHardDiskDrive -VMName $VMName -Path "$VMPath\$VMName.vhdx"
Add-VMDvdDrive -VMName $VMName -Path $ISOPath

Set-VMProcessor -VMName $VMName -Count 4
Set-VMMemory -VMName $VMName -DynamicMemoryEnabled $false
Set-VMFirmware -VMName $VMName -EnableSecureBoot On -SecureBootTemplate "MicrosoftUEFICertificateAuthority"
Set-VM -Name $VMName -AutomaticStartAction Start -AutomaticStartDelay 10 -AutomaticStopAction ShutDown

$DVD = Get-VMDvdDrive -VMName $VMName
Set-VMFirmware -VMName $VMName -FirstBootDevice $DVD

Start-VM -Name $VMName
```

---

## Step 4 — Install Ubuntu Server

Open **Hyper-V Manager** → connect to `Odoo19-Docker` and complete the installer:
- Select **Ubuntu Server**.
- Configure a **Static IPv4** (e.g. `192.168.1.50/24`) or keep DHCP.
- Use the entire disk.
- Create your user (e.g. `odoo_admin`) and hostname (e.g. `odoo19-srv`).
- Enable **`[X] Install OpenSSH server`**.
- Reboot when finished.

Eject the ISO and boot from disk (Windows PowerShell as Admin):

```powershell
Set-VMDvdDrive -VMName "Odoo19-Docker" -Path $null
$HDD = Get-VMHardDiskDrive -VMName "Odoo19-Docker"
Set-VMFirmware -VMName "Odoo19-Docker" -FirstBootDevice $HDD
```

---

## Step 5 — SSH into Ubuntu & Update Packages

Check the VM IP from **Windows PowerShell (Admin)**:

```powershell
(Get-VMNetworkAdapter -VMName "Odoo19-Docker").IPAddresses
```

*(Or inside the **Ubuntu Hyper-V console**, run `ip -br addr`.)*

*(Optional, if using DHCP and you want a static IP, run inside Ubuntu: update `/etc/netplan/50-cloud-init.yaml` and run `sudo chmod 600 /etc/netplan/50-cloud-init.yaml && sudo netplan apply`.)*

Connect from **Windows PowerShell**:

```powershell
ssh odoo_admin@<VM_IP>
```

Run inside the **Ubuntu SSH session** to update Ubuntu and install base tools:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl ca-certificates gnupg ufw
```

---

## Step 6 — Install Docker Engine & Docker Compose

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker

docker --version
docker compose version
```

---

## Step 7 — Set Up `/opt/odoo19` & Clone `OCA/payroll` (`19.0`)

```bash
sudo mkdir -p /opt/odoo19/{config,carton}
sudo chown -R $USER:$USER /opt/odoo19
cd /opt/odoo19

git clone --branch 19.0 --single-branch https://github.com/OCA/payroll.git /opt/odoo19/carton/oca_payroll
```

*(Optional)* Copy any custom modules from your dev machine's `carton/` folder:

```bash
scp -r /media/ahmed-hassan/dev/odoo/odoo-19/carton/<your_custom_module> odoo_admin@192.168.1.50:/opt/odoo19/carton/
```

Set permissions on the Ubuntu VM:

```bash
chmod -R a+rX /opt/odoo19/carton
```

---

## Step 8 — Create `.env`, `config/odoo.conf`, and `docker-compose.yml`

```bash
cat <<'EOF' > /opt/odoo19/.env
POSTGRES_USER=odoo
POSTGRES_PASSWORD=CHANGE_ME_STRONG_DB_PASSWORD
EOF
chmod 600 /opt/odoo19/.env
```

```bash
cat <<'EOF' > /opt/odoo19/config/odoo.conf
[options]
addons_path = /mnt/extra-addons/oca_payroll,/mnt/extra-addons/carton
admin_passwd = CHANGE_ME_STRONG_MASTER_PASSWORD
data_dir = /var/lib/odoo

db_host = db
db_port = 5432
db_user = odoo
db_password = CHANGE_ME_STRONG_DB_PASSWORD
db_maxconn = 64

workers = 2
max_cron_threads = 1
limit_time_cpu = 600
limit_time_real = 1200
limit_memory_hard = 2684354560
limit_memory_soft = 2147483648
limit_request = 8192

list_db = True
EOF
chmod 644 /opt/odoo19/config/odoo.conf
```

```bash
cat <<'EOF' > /opt/odoo19/docker-compose.yml
services:
  db:
    image: postgres:16
    container_name: odoo19-db
    restart: unless-stopped
    env_file:
      - .env
    environment:
      POSTGRES_DB: postgres
    volumes:
      - odoo-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-odoo} -d postgres"]
      interval: 5s
      timeout: 5s
      retries: 10

  odoo:
    image: odoo:19.0
    container_name: odoo19-app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    ports:
      - "8069:8069"
      - "8072:8072"
    volumes:
      - odoo-web-data:/var/lib/odoo
      - ./config/odoo.conf:/etc/odoo/odoo.conf:ro
      - ./carton:/mnt/extra-addons/carton:ro
      - ./carton/oca_payroll:/mnt/extra-addons/oca_payroll:ro

volumes:
  odoo-db-data:
  odoo-web-data:
EOF
```

---

## Step 9 — Start Odoo & Open Firewall

```bash
cd /opt/odoo19
docker compose up -d

sudo ufw allow OpenSSH
sudo ufw allow 8069/tcp
sudo ufw allow 8072/tcp
sudo ufw enable
sudo ufw status

docker compose ps
docker compose logs -f odoo
```

---

## Step 10 — Create/Restore Database & Install Payroll

1. Open `http://<VM_IP>:8069` in your browser.
2. Create a new database (using `admin_passwd` from `/opt/odoo19/config/odoo.conf`), **or** restore an existing `.zip` database backup at `http://<VM_IP>:8069/web/database/manager`.
3. Install `payroll` and `payroll_account`:
   - **Via UI**: **Settings** → **Activate the developer mode** → **Apps** → **Update Apps List** → search `payroll` → install **Payroll** (`payroll`) and **Payroll Accounting** (`payroll_account`).
   - **Via CLI**:
     ```bash
     cd /opt/odoo19
     docker compose exec odoo odoo -c /etc/odoo/odoo.conf -d <DB_NAME> -i payroll,payroll_account --stop-after-init
     docker compose restart odoo
     ```
4. Disable database listing once setup is complete:
   ```bash
   sed -i 's/^list_db = True/list_db = False/' /opt/odoo19/config/odoo.conf
   cd /opt/odoo19 && docker compose restart odoo
   ```
