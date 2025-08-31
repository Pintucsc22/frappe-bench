# Notes for Frappe Installation on Kali Linux

These notes provide explanations, reasoning, and best practices for the installation steps described in the README.

---

## 1. MariaDB and frappe_user

- Frappe requires a dedicated MariaDB user (`frappe_user`) to securely manage database operations.  
- Creating a separate database user isolates Frappe from the root account, improving security and maintainability.  
- Ensuring `mysql_native_password` authentication avoids access errors when Frappe connects to the database.  
- Granting all privileges with the `GRANT` command ensures Frappe can create, update, and delete tables as needed for sites.  
- Testing login as `frappe_user` verifies that the user is configured correctly and does not require root access.

---

## 2. Python Version and Compatibility

- Frappe officially supports Python 3.10 and above.  
- Some dependencies, like `lxml`, may fail on Python 3.13, which is the default version in Kali Linux.  
- Installing Python 3.11 ensures compatibility with all Frappe packages and avoids XML and compilation errors.  
- Compiling Python from source allows installation of a specific version without replacing the system Python.  
- Using `make altinstall` ensures that system Python (3.13) remains intact while Python 3.11 is available for Frappe.

---

## 3. Virtual Environment

- A virtual environment creates an isolated Python environment for Frappe.  
- It prevents conflicts with system Python packages and other projects.  
- Activating the virtual environment ensures that all pip installs and Frappe commands use Python 3.11.  
- Deactivating the environment returns the shell to system Python.

---

## 4. Pip Upgrade

- Upgrading pip inside the virtual environment ensures compatibility with modern Python packaging standards.  
- Frappe and its dependencies require pip version 20 or higher for proper installation.  
- This step avoids installation errors due to outdated pip behavior.

---

## 5. pipx Usage

- `pipx` is a tool for installing Python CLI applications in isolated environments.  
- Installing Frappe Bench via pipx avoids conflicts with other Python projects.  
- Each CLI tool installed with pipx is independent and can be easily updated or removed without affecting system Python or virtual environments.

---

## 6. Additional Pre-requisites

- **Node.js and Yarn**: Required to compile and manage frontend assets for Frappe.  
- **Redis**: Provides caching and real-time updates for improved performance.  
- **wkhtmltopdf**: Necessary for generating PDFs within Frappe. Must use a patched Qt version for compatibility.  
- **Build tools**: Required to compile native extensions for Python and Node.js packages.  
- **Cron**: Enables scheduled tasks for Frappe, such as notifications and automated processes.

---

## 7. Frappe Bench Initialization

- Initializing a Bench instance sets up the folder structure, configuration files, and dependencies required for multiple Frappe sites.  
- Creating a site within Bench associates it with the dedicated `frappe_user` database user and configures an admin password.  
- Starting the Bench server launches a local development environment where sites can be accessed and tested.  
- Bench manages tasks, caching, and real-time updates internally for smooth operation.

---

## 8. Key Principles

- **Isolation**: Always use virtual environments and pipx to avoid conflicts with system Python.  
- **Compatibility**: Ensure the Python version matches Frappe’s dependency requirements.  
- **Security**: Use a dedicated database user instead of root for site databases.  
- **Maintainability**: Virtual environments and pipx allow easy updates, removal, and reproducible installations.  
- **Stability**: Using `make altinstall` and a dedicated Python version prevents system instability.

---
