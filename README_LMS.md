
````markdown
# Frappe LMS Setup Guide (Kali Linux)

This guide explains how to properly clone, install, and run the Frappe LMS app 

---

## Prerequisites

Before installing the LMS app, ensure your Frappe environment is ready:

- Frappe Bench installed and running
- A site created (`lms.local`)
- `frappe_user` exists in MariaDB with proper privileges
- Python 3.11 environment activated (`env`)

Optional system packages:

```bash
sudo apt update
sudo apt install -y libxml2-dev libxslt1-dev python3-dev build-essential
````

---

## Step 1: Clone the LMS app

Navigate to your Bench `apps/` folder and clone the repository:

```bash
cd ~/frappe-bench/apps
git clone https://github.com/frappe/lms.git
```

* The folder `lms` should now exist in `apps/`.
* Make sure it contains `hooks.py` and `setup.py`.

---

## Step 2: Install LMS into your site

```bash
cd ~/frappe-bench
bench --site lms.local install-app lms
```

* This links the app to your site and creates necessary database tables.

---

## Step 3: Install Python dependencies (if needed)

Activate your virtual environment:

```bash
source env/bin/activate
```

* Upgrade pip, setuptools, and wheel:

```bash
pip install --upgrade pip setuptools wheel
```

* Fix any dependency issues like `lxml`:

```bash
pip install lxml==4.9.3 --use-pep517
```

---

## Step 4: Build LMS assets

Some apps require building frontend assets:

```bash
bench build --app lms
```

* Or build all apps:

```bash
bench build
```

---

## Step 5: Restart Bench

```bash
bench restart
bench start
```

* Open your browser at:

```
http://localhost:8000
```

* If using a custom domain `lms.local`, make sure `/etc/hosts` includes:

```
127.0.0.1 lms.local
```

---

## Step 6: Verify LMS installation

* Check installed apps:

```bash
bench --site lms.local list-apps
```

* Output should include:

```
frappe
lms
```

* If LMS is listed, it is installed correctly.

---

## Step 7: Troubleshooting 404 errors

1. **Site not created correctly**

```bash
bench new-site lms.local --force --mariadb-root-username frappe_user --mariadb-root-password your_password
```

2. **App not installed**

```bash
bench --site lms.local install-app lms
```

3. **Frontend assets missing**

```bash
bench build --app lms
```

4. **Server cache issues**

```bash
bench restart
```

5. **Virtual environment not active**

```bash
source env/bin/activate
```

---

## Notes

* Always install cloned apps into the site; cloning alone does not make them available.
* Pull updates from the GitHub repo and run migrations if the app changes:

```bash
git pull
bench --site lms.local migrate
bench build --app lms
```

* For multiple sites, use `--site [site_name]` with Bench commands.
* Use `bench --site lms.local doctor` to check for missing dependencies or misconfigurations.

---

