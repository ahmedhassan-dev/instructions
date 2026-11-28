# Odoo 19 + OCA Payroll on Windows Server (Hyper-V Ubuntu 24.04 + Docker)

## Step 1 — Check & Enable Hyper-V (Windows PowerShell as Admin)

> `Virtualization: Enabled` in Task Manager only confirms BIOS VT-x/AMD-V is enabled—not that the Hyper-V role is installed.

1. Open **Windows PowerShell (Admin)** (not Command Prompt `cmd.exe` and not PowerShell ISE): Right-click **Start** → **Windows PowerShell (Admin)**.
   - Confirm the prompt starts with `PS C:\...>` (if it doesn't, type `powershell` and press **Enter**; if `Get-WindowsFeature` still isn't recognized, the OS is Windows 10/11 rather than Windows Server).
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
4. If your NIC is a **Broadcom NetXtreme** adapter, disable VMQ so Hyper-V doesn't stall VM SSH or downloads (replace `"Ethernet"` with your adapter `Name`):
   ```powershell
   Disable-NetAdapterVmq -Name "Ethernet"
   ```

---

## Step 3 — Download Ubuntu 24.04 LTS ISO & Create VM (Windows PowerShell as Admin)

1. Check free space across drives so you pick a partition with enough space (e.g. `D:`):
   ```powershell
   Get-PSDrive -PSProvider FileSystem
   ```
2. Download the Ubuntu ISO (`$ProgressPreference = 'SilentlyContinue'` avoids slow PowerShell 5.1 progress-bar downloads; or use `curl.exe -L -o D:\ISOs\ubuntu-24.04-live-server-amd64.iso ...`):
   ```powershell
   $ProgressPreference = 'SilentlyContinue'
   New-Item -ItemType Directory -Force -Path D:\ISOs | Out-Null
   Invoke-WebRequest -Uri "https://releases.ubuntu.com/24.04/ubuntu-24.04.3-live-server-amd64.iso" -OutFile "D:\ISOs\ubuntu-24.04-live-server-amd64.iso"
   ```
3. Create and start the VM (sets `$ErrorActionPreference = "Stop"` so PowerShell stops immediately if any line fails):
   ```powershell
   $ErrorActionPreference = "Stop"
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

Open **Hyper-V Manager** → right-click `Odoo19-Docker` → **Connect**, click inside the console window, and complete the installer:
- **Keyboard**: Leave `English (US)` → **Done** *(do **not** select `Identify keyboard`; press `Esc` or `Cancel` if opened)*.
- **Network**: Select **Ubuntu Server**; configure a **Static IPv4** (if given one by IT) or keep DHCP → **Done**.
- **Mirror**: If the mirror check fails with **`403 Forbidden`** or DNS error, press **Done** (or temporarily set `eth0` IPv4 to **Disabled** and re-enable after install) to install offline from the ISO.
- **Storage**: Highlight **`[ Done ]`** (not `Reset`) → **Continue**.
- **Profile**: Enter your name, server name (`odoo19-srv`), username (`odoo_admin`), and password.
- **SSH Setup**: Check **`[X] Install OpenSSH server`** and leave **Import SSH key** set to **`No`**.
- **Featured Server Snaps**: Leave everything unchecked → **Done**.
- **If installer hangs on `connecting... /` for >1 minute**: Run `Restart-VM -Name "Odoo19-Docker" -Force` in PowerShell.
- **Finish**: Wait until **`Install complete!`** → **Reboot Now** (or `Please remove the installation medium`).

Only **after** `Install complete!`, eject the ISO, set the virtual hard disk as first boot device, and start Ubuntu (Windows PowerShell as Admin):

```powershell
Stop-VM -Name "Odoo19-Docker" -Force; Set-VMDvdDrive -VMName "Odoo19-Docker" -Path $null; $HDD = Get-VMHardDiskDrive -VMName "Odoo19-Docker"; Set-VMFirmware -VMName "Odoo19-Docker" -FirstBootDevice $HDD; Start-VM -Name "Odoo19-Docker"
```

*(If UEFI reports `No operating system was loaded`, Ubuntu didn't finish installing—re-attach the ISO with `Set-VMDvdDrive -VMName "Odoo19-Docker" -Path "D:\ISOs\ubuntu-24.04-live-server-amd64.iso"`, set `-FirstBootDevice $DVD`, and reinstall.)*

---

## Step 5 — SSH into Ubuntu, Verify Firewall/SSL & Update Packages

1. Check the VM IP from **Windows PowerShell (Admin)**:
   ```powershell
   (Get-VMNetworkAdapter -VMName "Odoo19-Docker").IPAddresses
   ```
   *(This can return empty until Hyper-V integration services are running. If empty, log in inside the **Hyper-V Manager → Connect** console and run `ip -br addr` **inside Ubuntu**—not PowerShell.)*
2. Connect from regular **Windows PowerShell** (`Win + R` → `powershell` — **do NOT use PowerShell ISE**, as `ssh` hangs silently on interactive prompts):
   ```powershell
   ssh odoo_admin@<VM_IP>
   ```
3. Run a firewall / SSL inspection check **inside the Ubuntu SSH session** before installing packages:
   ```bash
   curl -I https://get.docker.com
   ```
   - If you get **`403 Forbidden`**, **`Could not resolve host`**, or **`curl: (60) SSL certificate problem: self-signed certificate in certificate chain`** (corporate Sophos/FortiGate firewall):
     1. Ask IT to assign a static IP / DHCP reservation for the VM's MAC (`00:15:5d:01:db:00`), allow outbound DNS/HTTP/HTTPS (`archive.ubuntu.com`, `get.docker.com`, `download.docker.com`, `registry-1.docker.io`, `github.com`), and exempt the VM IP from SSL/TLS inspection (`Don't decrypt`).
     2. Or, if IT requires SSL inspection, copy the firewall Root CA `.crt` to Ubuntu (`scp D:\ISOs\company-ca.crt odoo_admin@<VM_IP>:~/company-ca.crt`) and trust it in Ubuntu:
        ```bash
        sudo cp ~/company-ca.crt /usr/local/share/ca-certificates/company-ca.crt && sudo update-ca-certificates
        ```
4. Update Ubuntu and install base tools (inside Ubuntu SSH):
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y git curl ca-certificates gnupg ufw
   ```

---

## Step 6 — Install Docker Engine & Docker Compose

Run **one line at a time** inside the Ubuntu SSH session (pasting multiple lines together in Windows console can scramble commands):

```bash
curl -fsSL https://get.docker.com | sudo sh
```

```bash
sudo systemctl enable --now docker && sudo usermod -aG docker $USER && newgrp docker
```

```bash
docker --version && docker compose version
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
