# PAUSE COFFEE — POS Sales Management System

## Project Overview

Pause Coffee POS is a web-based Point of Sale (POS) and Sales Management System designed to support the daily in-store operations of Pause Coffee.

The system allows Owners and Baristas to manage products, customer orders, payment records, inventory, sales reports, and user accounts. It also features automatic recipe-based ingredient deduction to improve inventory monitoring and operational accountability.

This system was developed as an academic group project for Systems Analysis and Design (SAD).

## System Features

- Sales Dashboard
- Product and Menu Management
- Orders and Sales Transactions
- Cash and Digital Payment Recording
- Pre-Shift and Post-Shift Inventory
- Automatic Recipe-Based Ingredient Deduction
- Live Ingredient Stock Monitoring
- Inventory Handover and Verification
- Inventory Correction and Audit History
- Sales History and Reports
- CSV Report Export
- Cancellations and Refunds
- User Account Management
- Role-Based Access Control
- Dark Mode Interface

## Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- PHP
- PHP Data Objects (PDO)

### Database
- MySQL 8.0

### Development Tools
- Visual Studio Code
- Docker Desktop
- phpMyAdmin
- Git
- GitHub

## System Requirements

- PHP with PDO MySQL extension enabled
- Docker Desktop
- MySQL 8.0 Docker image
- phpMyAdmin Docker image
- Git
- Modern web browser
- Windows PowerShell for the commands provided below

## Project Structure

```text
Pause-Coffee-POS/
├── api/
│   └── index.php
├── assets/
│   ├── css/
│   └── js/
│       └── app.js
├── config/
│   └── database.php
├── database/
│   └── pause_coffee.sql
├── icons/
├── index.html
├── manifest.webmanifest
├── sw.js
└── README.md
```

## Installation and Setup

The following instructions are intended for a fresh local installation using PHP, Docker, MySQL, and phpMyAdmin.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Miadeles/Pause-Coffee-POS.git
cd Pause-Coffee-POS
```

### Step 2: Start Docker Desktop

Open Docker Desktop and wait until the Docker engine is running.

Verify the Docker installation:

```bash
docker --version
```

### Step 3: Download the Docker Images

```bash
docker pull mysql:8.0
docker pull phpmyadmin:latest
```

### Step 4: Create a Docker Network

```bash
docker network create pause-coffee-network
```

### Step 5: Create the MySQL Container

Replace YOUR_LOCAL_PASSWORD with a secure password of your choice.

```bash
docker run -d --name pause-coffee-mysql --network pause-coffee-network -e MYSQL_ROOT_PASSWORD=YOUR_LOCAL_PASSWORD -e MYSQL_DATABASE=pause_coffee -v pause-coffee-db-data:/var/lib/mysql -p 127.0.0.1:3314:3306 mysql:8.0
```

### Step 6: Create the phpMyAdmin Container

```bash
docker run -d --name pause-coffee-phpmyadmin --network pause-coffee-network -e PMA_HOST=pause-coffee-mysql -e PMA_PORT=3306 -p 127.0.0.1:8084:80 phpmyadmin:latest
```

### Step 7: Verify the Docker Containers

```bash
docker ps
```

The following containers should be running:

- pause-coffee-mysql
- pause-coffee-phpmyadmin

Wait until MySQL has completed its initialization before proceeding.

If the container names, network name, or ports are already in use, reuse the appropriate existing resources or configure different names and available ports.

### Step 8: Import the Database

1. Open http://localhost:8084 in your browser.
2. Log in using root as the username and your configured MySQL password.
3. Select the empty pause_coffee database.
4. Click the Import tab.
5. Select the following SQL file:

   database/pause_coffee.sql

6. Click Import and wait for the process to finish.

The SQL file contains:

- 15 database tables
- 23 foreign key definitions
- Six initial beverage products

Existing user accounts and historical audit logs are not included in this repository.

**Important:** Import the SQL file into a fresh, empty database only. Do not reimport the full schema into an existing working database.

### Step 9: Configure the Database Connection

Open a PowerShell terminal inside the project directory.

Execute the following commands:

```powershell
$env:DB_HOST = "127.0.0.1"
$env:DB_PORT = "3314"
$env:DB_NAME = "pause_coffee"
$env:DB_USER = "root"
$env:DB_PASS = "YOUR_LOCAL_PASSWORD"
```

Replace YOUR_LOCAL_PASSWORD with the password configured when creating the MySQL container.

The application uses environment variables to configure its database connection without requiring database credentials to be stored directly in the source code.

These environment variables apply to the current PowerShell session and must be configured again when opening a new terminal.

### Step 10: Verify the Database Connection

```powershell
php -r "require 'config/database.php'; echo db()->query('SELECT DATABASE()')->fetchColumn(), PHP_EOL;"
```

Expected output:

```text
pause_coffee
```

### Step 11: Start the PHP Development Server

In the same PowerShell terminal, execute:

```bash
php -S 127.0.0.1:8000
```

Open the application in your browser:

http://127.0.0.1:8000

### Step 12: Initialize the System

During the first launch of a fresh installation:

1. Enter the Owner's name.
2. Create a username with at least three characters.
3. Create a password with at least ten characters.
4. Click Initialize System.
5. Sign in using the newly created Owner account.

Sample beverage products will be added only if no products exist.

No default Owner or Barista login credentials are provided.

The Owner can create additional user accounts through the User Accounts module.

## User Roles

### Owner

The Owner is responsible for system administration and business monitoring.

The Owner can:

- Access the sales dashboard.
- Manage products and menu availability.
- Create and manage user accounts.
- Configure ingredient recipes.
- Monitor ingredient stock levels.
- Review inventory records and corrections.
- Monitor sales and payment records.
- Access sales history and reports.
- Perform authorized operational transactions.

### Barista

The Barista is responsible for daily sales and inventory operations.

The Barista can:

- View available menu products.
- Process customer orders.
- Record cash and digital payments.
- Generate transaction receipts.
- Record pre-shift inventory.
- Record post-shift inventory.
- Review inventory handovers.
- Perform permitted inventory corrections.
- Access permitted sales and operational records.

## Automatic Ingredient Deduction

The system supports automatic ingredient deduction based on predefined beverage recipes.

Each product must have a configured recipe containing the required ingredient quantities for one serving.

For example, if a beverage requires 18 grams of coffee beans, selling two servings will deduct 36 grams from the available coffee bean stock.

The server validates stock availability and recipe completeness before completing a sale.

Order recording, ingredient deduction, and stock movement logging are performed within one database transaction.

Insufficient ingredient stock prevents the sale from being completed.

## Inventory Workflow

1. The Barista records their actual pre-shift ingredient quantities before starting sales.

2. The recorded pre-shift quantities initialize the current ingredient stock balances.

3. The Owner opens the Inventory & Recipes module and configures the ingredient quantities required for each menu product.

4. The Barista processes customer orders and records the corresponding payments.

5. The system validates ingredient availability and recipe completeness before completing each sale.

6. Completed sales automatically deduct the corresponding recipe ingredients and generate stock movement records.

7. At the end of the shift, the outgoing Barista manually counts the remaining ingredients and submits the post-shift inventory.

8. The submitted post-shift count reconciles the actual remaining quantities with the live stock balances. Any adjustment is recorded in the stock movement history.

9. The incoming Barista independently records their own pre-shift inventory before reviewing the outgoing Barista's post-shift inventory.

10. The incoming Barista reviews the previous inventory handover and records an approval or flags discrepancies.

11. Inventory corrections are recorded with their corresponding reasons and responsible users for accountability.

Only one selling shift can be active at a time.

Pre-shift inventory corrections during an active shift adjust the live ingredient stock and generate an audit movement.

Historical inventory corrections do not silently alter current stock balances.

## Database Management

The system uses MySQL 8.0 as its relational database management system.

The database consists of the following 15 tables:

1. audit_logs
2. ingredients
3. ingredient_stock
4. ingredient_stock_movements
5. inventory_count_corrections
6. inventory_entries
7. inventory_handovers
8. inventory_shifts
9. inventory_shift_counts
10. orders
11. order_items
12. products
13. product_recipes
14. refunds
15. users

The database schema includes 23 foreign key definitions to establish relationships between the corresponding tables.

The provided SQL file is intended for fresh installation and academic demonstration.

## Payment Recording

The system supports two payment methods:

- Cash Payment
- Digital Payment

For cash payments, the system records the amount received and calculates the corresponding change.

For digital payments, the Barista manually verifies the payment and records the payment reference.

The system does not directly integrate with electronic wallets, online banking platforms, or automated payment gateways.

## Sales Reports

The system provides sales history and transaction reports based on recorded completed orders.

Users can filter sales records according to:

- Date
- Morning Shift
- Afternoon Shift

Sales reports can also be exported in CSV format.

## Important Limitations

- Existing historical orders are not retroactively deducted from ingredient inventory.

- Every sold product must have a configured recipe.

- Ingredient measurement units must match the units used in inventory records.

- The system does not automatically convert ingredient measurement units.

- Refunds do not automatically restore ingredient stock because the beverages may have already been prepared.

- Physical stock adjustments must be recorded through the appropriate inventory correction procedures.

- Recipes should not be modified during an active shift without operational approval because changes affect subsequent orders.

- Digital payments require manual verification.

- Account access must remain role-based.

- Customer ordering, payroll management, and supplier procurement are outside the scope of the system.

- The PHP development server is intended for local development and demonstration, not production deployment.

- This system is an academic development build and has not undergone comprehensive production or security validation.

## Testing and Verification

The following initial installation checks were completed successfully using a separate test database:

- MySQL database schema import
- Verification of all 15 database tables
- Verification of 23 foreign key definitions
- PHP database connection
- PHP syntax validation
- Initial Owner account creation
- Owner login
- Dashboard loading
- Product and menu loading
- Preservation of six initial beverage products
- Duplicate sample product prevention
- Owner logout

The original working database was preserved during fresh installation testing.

Additional testing is recommended for:

- Multiple Barista accounts
- Complete sales transactions
- Concurrent checkout operations
- Automatic ingredient deduction
- Insufficient stock validation
- Inventory handovers
- Inventory corrections
- Refund transactions
- Role-based access enforcement
- Security and production deployment

## Database Backup and Existing Installations

Before modifying or upgrading an existing installation:

1. Back up the existing project files.
2. Back up the existing MySQL database.
3. Review any required database schema changes.
4. Test changes using a separate database before applying them to the working system.

Do not import the complete database schema into an existing working database.

This repository does not include a separate database upgrade migration script.

## Stopping the System

To stop the PHP development server, press:

```text
Ctrl + C
```

To stop the Docker containers:

```bash
docker stop pause-coffee-mysql pause-coffee-phpmyadmin
```

To start the existing Docker containers again:

```bash
docker start pause-coffee-mysql pause-coffee-phpmyadmin
```

Configure the required database environment variables before restarting the PHP development server.

## Acknowledgments

This system was developed collaboratively as an academic group project for Systems Analysis and Design (SAD).


Original Project Repository:

https://github.com/angelinamontes45-art/Pause-Coffee

This repository contains a separate academic submission copy with revised installation documentation, sanitized database records, and minor initialization improvements.

## Disclaimer

This project is intended for academic, educational, and demonstration purposes.

Additional functionality, security, performance, and deployment testing must be conducted before implementing the system in an actual business environment.