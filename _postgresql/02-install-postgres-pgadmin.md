---
layout: page
title: Install PostgreSQL & pgAdmin
permalink: /postgresql/install-postgres-pgadmin/
nav_order: 3
---

# Installing PostgreSQL and pgAdmin

To practice SQL locally, you need two tools:
1. **PostgreSQL Server & `psql`** — the database engine and command-line client.
2. **pgAdmin 4** — a graphical UI (GUI) to browse tables and run SQL queries visually.

---

## Installing on Windows

1. Visit the official PostgreSQL Windows download page: [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/){:target="_blank" rel="noopener"} and click **Download the installer**.
2. Choose the latest PostgreSQL version (e.g., PostgreSQL 17) for Windows x86-64 and run the `.exe` installer.
3. On the **Select Components** screen, keep all defaults checked:
   * PostgreSQL Server
   * **pgAdmin 4**
   * Command Line Tools (`psql`)
4. Enter a password for the default superuser **`postgres`** (remember this password!).
5. Keep the default port **`5432`** and locale, then finish installation.

### Verify on Windows (Command Prompt / PowerShell)

```bash
psql --version
```

Example Output
{: .label .label-green }
```text
psql (PostgreSQL) 17.x
```

You can also open **SQL Shell (psql)** or **pgAdmin 4** from the Windows Start Menu.

---

## Installing on Ubuntu / Linux

### 1. Install PostgreSQL Server

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```

Check that the PostgreSQL service is running:

```bash
sudo systemctl status postgresql
```

### 2. Set a Password for the `postgres` User

On Ubuntu, connect using the `postgres` system account and set a password (needed to log in from pgAdmin 4):

```bash
sudo -u postgres psql -c "\password postgres"
```

### 3. Install pgAdmin 4 on Ubuntu

Install pgAdmin 4 from the official pgAdmin repository:

```bash
curl -fsS https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo gpg --dearmor -o /usr/share/keyrings/packages-pgadmin-org.gpg
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/packages-pgadmin-org.gpg] https://ftp.pgadmin.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list'
sudo apt update
sudo apt install -y pgadmin4-desktop
```

---

## Your First Connection Check

### Using `psql` (Terminal)

Connect to PostgreSQL as the `postgres` user:

```bash
psql -U postgres -h localhost
```

Once inside the `psql` prompt (`postgres=#`), try these basic commands:

```sql
SELECT version();
```

Useful `psql` shortcut commands:

| Command | Purpose |
|:--------|:--------|
| `\l` | List all databases |
| `\c db_name` | Connect (switch) to another database |
| `\dt` | List all tables in the current database |
| `\d table_name` | Show columns and constraints of a table |
| `\q` | Quit `psql` |

### Using pgAdmin 4 (GUI)

1. Open **pgAdmin 4** and set a master password if asked.
2. Expand **Servers** in the left panel (or right-click **Servers → Register → Server...**).
3. Use Host: `localhost`, Port: `5432`, Username: `postgres`, and your `postgres` password.
4. Click a database → open **Tools → Query Tool**, paste SQL, and press **F5** (or click the **Execute** play button).
