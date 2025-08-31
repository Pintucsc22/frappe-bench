
````markdown
# Frappe Installation Guide (Kali Linux)

This repository documents the installation of Frappe on Kali Linux.  
It includes pre-requisites, installation steps, MariaDB setup, Python setup with virtual environment, pipx installation, and Frappe Bench initialization.

---

## Pre-requisites

Before installing Frappe, ensure your system has the following software and versions installed:

| Software         | Minimum Version | Recommended / Notes |
|-----------------|----------------|-------------------|
| MariaDB          | 10.6.6+        | 11.3+ recommended on develop branch |
| Python           | 3.10+          | We recommend 3.11 for compatibility |
| NodeJS           | 18+            | - |
| Redis            | 6              | Used for caching and realtime updates |
| Yarn             | 1.12+          | JavaScript dependency manager |
| pip              | 20+            | Python dependency manager |
| wkhtmltopdf      | 0.12.5         | Must include patched Qt (for PDF generation) |
| cron             | N/A            | For bench scheduled jobs (e.g., automated certificate generation) |

---

## Step 1: Update system packages

```bash
sudo apt update && sudo apt upgrade -y
````

---

## Step 2: Install MariaDB

```bash
sudo apt install mariadb-server mariadb-client libmariadb-dev pkg-config python3-dev build-essential
```

---

## Step 3: Secure MariaDB

```bash
sudo mariadb-secure-installation
```

* Set root password: `Y`
* Remove anonymous users: `Y`
* Disallow root login remotely: `Y`
* Remove test database: `Y`
* Reload privilege tables: `Y`

---

## Step 4: Setup `frappe_user`

Frappe requires a dedicated MariaDB user (`frappe_user`) for database operations.

### 1. Login as root

```bash
sudo mariadb
```

### 2. Check if `frappe_user` exists

```sql
SELECT user, host, plugin FROM mysql.user WHERE user='frappe_user';
```

* If no rows are returned, the user does not exist.

### 3a. Create `frappe_user` (if it doesn’t exist)

```sql
CREATE USER 'frappe_user'@'localhost' IDENTIFIED BY 'StrongPasswordHere';
```

### 3b. Ensure `frappe_user` uses password authentication

```sql
ALTER USER 'frappe_user'@'localhost' IDENTIFIED VIA mysql_native_password USING PASSWORD('StrongPasswordHere');
```

### 4. Grant privileges

```sql
GRANT ALL PRIVILEGES ON *.* TO 'frappe_user'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

### 5. Verify

```sql
SELECT user, host, plugin FROM mysql.user WHERE user='frappe_user';
```

* Output should show: `frappe_user | localhost | mysql_native_password`.

### 6. Test login

```bash
mariadb -u frappe_user -p
```

* Enter the password you set. You should see the MariaDB prompt without using `sudo`.

---

## Step 5: Python 3.11 Setup

Frappe requires Python 3.10+, but some dependencies (like `lxml`) may fail on Python 3.13.
We recommend compiling **Python 3.11 from source**.

```bash
sudo apt install build-essential libffi-dev libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev libncursesw5-dev xz-utils tk-dev libxml2-dev \
libxmlsec1-dev liblzma-dev wget -y
```

---

## Step 6: Download and compile Python 3.11

```bash
cd /usr/src
sudo wget https://www.python.org/ftp/python/3.11.9/Python-3.11.9.tgz
sudo tar xvf Python-3.11.9.tgz
cd Python-3.11.9
sudo ./configure --enable-optimizations
sudo make -j $(nproc)
sudo make altinstall
```

> `make altinstall` ensures `python3.11` is installed without replacing the system Python (3.13).

---

## Step 7: Create a virtual environment

```bash
cd ~/frappe-bench
python3.11 -m venv env
source env/bin/activate
```

* Your prompt should now show `(env)`.

---

## Step 8: Upgrade pip inside virtual environment

```bash
pip install --upgrade pip
```

---

## Step 9: Install pipx

```bash
python3.11 -m pip install --user pipx
python3.11 -m pipx ensurepath
```

* `pipx` allows installing CLI tools like Frappe Bench in isolated environments.

---

## Step 10: Install Frappe Bench using pipx

```bash
pipx install frappe-bench
```

* Frappe Bench CLI is now isolated and uses Python 3.11.

---

## Step 11: Install Additional Pre-requisites

Before running `bench start`, install required packages:

```bash
# Node.js and Yarn
sudo npm install -g yarn

# Redis
sudo apt install redis-server -y
sudo systemctl enable redis-server
sudo systemctl start redis-server
redis-cli ping  # should return PONG

# wkhtmltopdf (Qt patched version)
sudo apt install xfonts-75dpi xfonts-base -y
wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.6-1/wkhtmltox_0.12.6-1.bionic_amd64.deb
sudo dpkg -i wkhtmltox_0.12.6-1.bionic_amd64.deb
sudo apt install -f -y
wkhtmltopdf --version

# Build tools for Node.js packages
sudo apt install build-essential libssl-dev -y

# Cron (for scheduled jobs)
sudo apt install cron -y
sudo systemctl enable cron
sudo systemctl start cron
```

---

## Step 12: Initialize Frappe Bench

```bash
bench init frappe-bench --frappe-branch version-15
cd frappe-bench
```

---

## Step 13: Create a new Frappe site

```bash
bench new-site site1.local
```

* Use `frappe_user` as the database username
* Enter the database password set earlier
* Set an admin password for the Frappe site

---

## Step 14: Start Frappe server

```bash
bench start
```

* Open `http://localhost:8000` in your browser

---

## Notes

For additional tips, troubleshooting, and Python installation details, see [NOTES.md](NOTES.md)

