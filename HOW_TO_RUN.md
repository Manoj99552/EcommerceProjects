# 🚀 How to Run the eCommerce Application

This guide walks you through setting up and running both the **Spring Boot Backend** and the **React Frontend** of this eCommerce application on your local machine — step by step.

---

## 📋 Table of Contents

1. [Prerequisites](#-prerequisites)
2. [Step 1 — Clone the Repository](#-step-1--clone-the-repository)
3. [Step 2 — Set Up MySQL Database](#-step-2--set-up-mysql-database)
4. [Step 3 — Configure Database Credentials](#-step-3--configure-database-credentials)
5. [Step 4 — Set JAVA_HOME](#-step-4--set-java_home)
6. [Step 5 — Run the Backend (Spring Boot)](#-step-5--run-the-backend-spring-boot)
7. [Step 6 — Install Node.js](#-step-6--install-nodejs)
8. [Step 7 — Run the Frontend (React)](#-step-7--run-the-frontend-react)
9. [Step 8 — Access the Application](#-step-8--access-the-application)
10. [Step 9 — Setting Up Admin Access](#-step-9--setting-up-admin-access)
11. [Troubleshooting](#-troubleshooting)

---

## 🧰 Prerequisites

Before you begin, make sure the following software is installed on your machine:

| Software       | Minimum Version | Download Link                                      |
| -------------- | --------------- | -------------------------------------------------- |
| **Java (JDK)** | 17 or higher    | https://adoptium.net/                              |
| **Maven**      | 3+              | _(Included via Maven Wrapper in the project)_      |
| **MySQL**      | 8.0+            | https://dev.mysql.com/downloads/installer/         |
| **Node.js**    | 16+             | https://nodejs.org/                                |
| **Git**        | Any             | https://git-scm.com/downloads                      |

### How to verify installations

Open a terminal (Command Prompt or PowerShell) and run:

```bash
# Check Java version
java -version
# Expected output: openjdk version "17.x.x" or higher

# Check Node.js version
node -v
# Expected output: v16.x.x or higher

# Check npm version
npm -v
# Expected output: 8.x.x or higher

# Check MySQL
mysql --version
# Expected output: mysql  Ver 8.x.x
```

> **💡 Tip:** If Node.js is not installed, you can quickly install it on Windows using:
> ```powershell
> winget install OpenJS.NodeJS.LTS
> ```

---

## 📥 Step 1 — Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/Vivekgupta96/eCommerce-Application.git
cd eCommerce-Application
```

The project has the following structure:

```
eCommerce-Application/
├── eCommersApp/          ← Spring Boot Backend
│   ├── src/
│   ├── pom.xml
│   └── mvnw / mvnw.cmd  ← Maven Wrapper (no need to install Maven separately)
├── frontend/             ← React Frontend
│   ├── src/
│   └── package.json
├── README.md
└── HOW_TO_RUN.md         ← This file
```

---

## 🗄️ Step 2 — Set Up MySQL Database

### 2.1 — Make sure MySQL is running

On Windows, MySQL usually runs as a service. You can verify by:

1. Press `Win + R`, type `services.msc`, and press Enter
2. Look for **MySQL** or **MySQL80** in the list
3. Make sure its status is **Running**. If not, right-click → **Start**

### 2.2 — Create the database

Open a terminal and connect to MySQL:

```bash
mysql -u root -p
```

> Enter your MySQL root password when prompted. If you haven't set a password, just press Enter.

Once inside the MySQL shell, create the database:

```sql
CREATE DATABASE IF NOT EXISTS ecomdb;
```

Verify it was created:

```sql
SHOW DATABASES;
```

You should see `ecomdb` in the list. Type `exit` to leave the MySQL shell.

---

## ⚙️ Step 3 — Configure Database Credentials

Open the file:

```
eCommersApp/src/main/resources/application.properties
```

You'll see something like this:

```properties
# MySQL database connection settings
spring.datasource.url=jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3306}/${DB_NAME:ecomdb}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:}

# Hibernate DDL Auto settings
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### What to change:

- **`spring.datasource.username`** — Replace `root` with your MySQL username (default is usually `root`)
- **`spring.datasource.password`** — Add your MySQL password after `DB_PASSWORD:`

**Example** — If your MySQL password is `MyPassword123`:

```properties
spring.datasource.password=${DB_PASSWORD:MyPassword123}
```

**Example** — If your MySQL has no password (empty):

```properties
spring.datasource.password=${DB_PASSWORD:}
```

> **⚠️ Important:** The `spring.jpa.hibernate.ddl-auto=update` setting means Hibernate will **automatically create all the required tables** in the database when you start the application. You don't need to run any SQL scripts manually!

---

## ☕ Step 4 — Set JAVA_HOME

The Maven Wrapper (`mvnw`) requires the `JAVA_HOME` environment variable to be set.

### Find your Java installation path

Run this in PowerShell:

```powershell
Get-Command java | Select-Object -ExpandProperty Source
```

This will output something like:

```
C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot\bin\java.exe
```

The `JAVA_HOME` path is everything **before** `\bin\java.exe`:

```
C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot
```

### Option A: Set temporarily (for current terminal session only)

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot"
```

### Option B: Set permanently (recommended)

1. Press `Win + R`, type `sysdm.cpl`, press Enter
2. Go to **Advanced** tab → **Environment Variables**
3. Under **System variables**, click **New**
4. Variable name: `JAVA_HOME`
5. Variable value: `C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot`
6. Click **OK** on all dialogs
7. **Restart your terminal** for changes to take effect

### Verify JAVA_HOME

```powershell
echo $env:JAVA_HOME
# Should print: C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot
```

---

## ▶️ Step 5 — Run the Backend (Spring Boot)

### 5.1 — Navigate to the backend directory

```powershell
cd eCommersApp
```

### 5.2 — Build and run the application

**On Windows (PowerShell or CMD):**

```powershell
.\mvnw clean spring-boot:run
```

**On macOS / Linux:**

```bash
./mvnw clean spring-boot:run
```

### 5.3 — Wait for startup

The first run will download all Maven dependencies, which may take a few minutes. Watch for this line in the output:

```
Started EcomApplication in X.XXX seconds
Application started........................
```

✅ **The backend is now running on `http://localhost:8080`**

> **💡 Tip:** Keep this terminal window open! The backend needs to stay running while you use the application.

---

## 📦 Step 6 — Install Node.js

If Node.js is not already installed, install it:

### Option A: Using winget (Windows — quickest)

```powershell
winget install OpenJS.NodeJS.LTS
```

> After installation, **close and reopen your terminal** so that `npm` is available in your PATH.

### Option B: Manual download

1. Go to https://nodejs.org/
2. Download the **LTS** version
3. Run the installer with default options
4. Restart your terminal

### Verify Node.js installation

```bash
node -v
npm -v
```

---

## 🌐 Step 7 — Run the Frontend (React)

Open a **new terminal window** (keep the backend running in the other one).

### 7.1 — Navigate to the frontend directory

```powershell
cd frontend
```

### 7.2 — Install dependencies

```bash
npm install
```

This will download all required packages listed in `package.json`. It may take 1-2 minutes.

> You may see some deprecation warnings — these are safe to ignore.

### 7.3 — Start the development server

```bash
npm start
```

Wait for the output:

```
Compiled successfully!

You can now view frontend in the browser.

  Local:            http://localhost:3000
```

✅ **The frontend is now running on `http://localhost:3000`**

Your browser should automatically open to `http://localhost:3000`. If it doesn't, open it manually.

---

## 🌍 Step 8 — Access the Application

Once both backend and frontend are running, you can access:

| What                        | URL                                          |
| --------------------------- | -------------------------------------------- |
| **Frontend (React App)**    | http://localhost:3000                         |
| **Backend API**             | http://localhost:8080                         |
| **Swagger API Docs**        | http://localhost:8080/swagger-ui/index.html   |

---

## 🔐 Step 9 — Setting Up Admin Access

By default, the application only has regular user registration. To create an **admin account**, you need to insert it directly into the database.

### 9.1 — Open MySQL shell

```bash
mysql -u root -p
```

### 9.2 — Run these SQL commands

```sql
USE ecomdb;

INSERT INTO users (email, password, first_name, last_name, phone_number, user_role, user_account_status)
VALUES ('admin@gmail.com', 'admin@1234', 'Admin', 'Admin', '9999999999', 'ROLE_ADMIN', 'ACTIVE');
```

### 9.3 — Login as Admin

1. Go to the frontend at http://localhost:3000
2. Navigate to the **footer section** of the Home page
3. Click on **"Admin Access"** (right side of the footer)
4. Login with:
   - **Email:** `admin@gmail.com`
   - **Password:** `admin@1234`

---

## 🛠️ Troubleshooting

### ❌ Error: `JAVA_HOME not found`

**Cause:** The `JAVA_HOME` environment variable is not set.

**Fix:** Follow [Step 4](#-step-4--set-java_home) above.

---

### ❌ Error: `release version 21 not supported`

**Cause:** The `pom.xml` is configured for Java 21, but you have Java 17 installed.

**Fix:** Open `eCommersApp/pom.xml` and change:

```xml
<!-- Change this -->
<java.version>21</java.version>

<!-- To this -->
<java.version>17</java.version>
```

Then clean and rebuild:

```powershell
.\mvnw clean spring-boot:run
```

---

### ❌ Error: `UnsupportedClassVersionError: class file version 65.0`

**Cause:** Old compiled `.class` files from a previous Java 21 build are still in the `target/` folder.

**Fix:** Run with `clean` to delete old compiled files:

```powershell
.\mvnw clean spring-boot:run
```

---

### ❌ Error: `Access denied for user 'root'@'localhost'`

**Cause:** The MySQL password in `application.properties` doesn't match your actual MySQL password.

**Fix:** Open `eCommersApp/src/main/resources/application.properties` and update the password. See [Step 3](#️-step-3--configure-database-credentials).

---

### ❌ Error: `Unable to determine Dialect without JDBC metadata`

**Cause:** MySQL is not running, or the `ecomdb` database doesn't exist.

**Fix:**
1. Make sure MySQL service is running (check `services.msc`)
2. Create the database — see [Step 2](#️-step-2--set-up-mysql-database)

---

### ❌ Error: `npm is not recognized`

**Cause:** Node.js is not installed or the terminal wasn't restarted after installation.

**Fix:**
1. Install Node.js — see [Step 6](#-step-6--install-nodejs)
2. **Close and reopen your terminal** after installation

---

### ❌ Error: `running scripts is disabled on this system`

**Cause:** PowerShell execution policy blocks npm scripts.

**Fix:** Run this in PowerShell as Administrator:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

---

## 📝 Quick Start Summary

```bash
# Terminal 1 — Backend
cd eCommersApp
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot"
.\mvnw clean spring-boot:run

# Terminal 2 — Frontend
cd frontend
npm install
npm start
```

Then open 👉 **http://localhost:3000** in your browser.

---

**Happy Coding! 🎉**
