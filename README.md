# Inventory Database Management System

![Database Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Database](https://img.shields.io/badge/Database-MySQL%208.0+-orange)
![License](https://img.shields.io/badge/License-MIT-green)

A comprehensive, production-ready inventory management database system built with MySQL. This project demonstrates best practices in database design, relationships, and data management with 1,150+ seed records across 5 interconnected tables.

## 🎯 Project Overview

This Inventory Database Management System is a complete solution for managing product inventory, suppliers, warehouse locations, transactions, and purchase orders. The system is production-ready and includes:

- **5 Core Tables** with proper normalization
- **1,150+ Sample Records** for immediate testing
- **Complete Relationships** with foreign keys
- **Data Integrity** through constraints
- **Sample Data** across multiple categories and locations

### Key Features

✅ **Products Management** - Track 250+ products with categories, pricing, and stock levels  
✅ **Supplier Management** - Manage 100+ suppliers with contact details  
✅ **Inventory Tracking** - Monitor 400+ inventory records across multiple warehouses  
✅ **Transaction History** - Track 300+ transactions for auditing and reporting  
✅ **Purchase Orders** - Manage 100+ purchase orders with delivery tracking  
✅ **Complete Relationships** - Foreign key constraints ensure data integrity  
✅ **Reverse Engineered** - Created using MySQL Workbench reverse engineering

---

## 📊 Database Schema

### Table Structure

```
InventoryDB/
├── products (250 records)
│   ├── product_id (PK)
│   ├── product_name
│   ├── sku (UNIQUE)
│   ├── category
│   ├── unit_price
│   ├── reorder_level
│   └── current_stock
│
├── suppliers (100 records)
│   ├── supplier_id (PK)
│   ├── supplier_name
│   ├── contact_person
│   ├── contact_email
│   ├── phone_number
│   ├── address
│   ├── city
│   └── country
│
├── inventory (400 records)
│   ├── inventory_id (PK)
│   ├── product_id (FK)
│   ├── warehouse_location
│   ├── quantity
│   ├── supplier_id (FK)
│   ├── last_updated
│   ├── minimum_stock
│   └── maximum_stock
│
├── transactions (300 records)
│   ├── transaction_id (PK)
│   ├── product_id (FK)
│   ├── transaction_type (ENUM)
│   ├── quantity
│   ├── transaction_date
│   ├── unit_cost
│   ├── total_value
│   └── notes
│
└── purchase_orders (100 records)
    ├── po_id (PK)
    ├── supplier_id (FK)
    ├── order_date
    ├── expected_delivery_date
    ├── actual_delivery_date
    ├── status (ENUM)
    └── total_amount
```

---

## 🚀 Quick Start

### Prerequisites

- MySQL Server 8.0 or higher
- MySQL Workbench or MySQL Command Line Client
- 2MB disk space for database files
- Basic SQL knowledge

### Installation (5 Minutes)

#### Step 1: Create Database
```bash
mysql -u root -p
```

```sql
CREATE DATABASE InventoryDB;
USE InventoryDB;
```

#### Step 2: Import Database Schema and Data
```bash
# Option A: Command Line
mysql -u root -p InventoryDB < inventoryDB-SQL.sql

# Option B: Using MySQL Workbench
# File → Open SQL Script → inventoryDB-SQL.sql → Execute
```

#### Step 3: Verify Installation
```sql
-- Check tables
SHOW TABLES;

-- Verify record counts
SELECT COUNT(*) as product_count FROM products;        -- 250
SELECT COUNT(*) as supplier_count FROM suppliers;      -- 100
SELECT COUNT(*) as inventory_count FROM inventory;     -- 400
SELECT COUNT(*) as transaction_count FROM transactions;-- 300
SELECT COUNT(*) as po_count FROM purchase_orders;      -- 100
```

#### Step 4: Test with Sample Query
```sql
SELECT p.product_name, p.sku, p.category, 
       i.quantity, i.warehouse_location, s.supplier_name
FROM products p
JOIN inventory i ON p.product_id = i.product_id
JOIN suppliers s ON i.supplier_id = s.supplier_id
LIMIT 10;
```

---

## 📈 Useful Queries

### 1. Low Stock Alert
Identify products below minimum stock levels:
```sql
SELECT p.product_name, i.quantity, i.minimum_stock, 
       i.warehouse_location, s.supplier_name
FROM inventory i
JOIN products p ON i.product_id = p.product_id
JOIN suppliers s ON i.supplier_id = s.supplier_id
WHERE i.quantity < i.minimum_stock
ORDER BY i.quantity ASC;
```

### 2. Supplier Performance
Analyze supplier delivery performance:
```sql
SELECT s.supplier_name, 
       COUNT(po.po_id) as total_orders,
       SUM(po.total_amount) as total_spent,
       ROUND(AVG(DATEDIFF(po.actual_delivery_date, po.order_date)), 2) as avg_delivery_days,
       SUM(CASE WHEN po.status = 'Received' THEN 1 ELSE 0 END) as completed_orders
FROM suppliers s
LEFT JOIN purchase_orders po ON s.supplier_id = po.supplier_id
GROUP BY s.supplier_id, s.supplier_name
ORDER BY total_spent DESC;
```

### 3. Sales by Category
Revenue and units sold by product category:
```sql
SELECT p.category, 
       COUNT(DISTINCT t.transaction_id) as total_transactions,
       SUM(t.quantity) as total_units_sold,
       SUM(t.total_value) as total_revenue,
       ROUND(AVG(t.total_value), 2) as avg_transaction_value
FROM transactions t
JOIN products p ON t.product_id = p.product_id
WHERE t.transaction_type = 'Sale'
GROUP BY p.category
ORDER BY total_revenue DESC;
```

### 4. Warehouse Inventory Value
Calculate inventory value by warehouse location:
```sql
SELECT i.warehouse_location,
       COUNT(DISTINCT i.product_id) as unique_products,
       SUM(i.quantity) as total_quantity,
       ROUND(SUM(i.quantity * p.unit_price), 2) as total_value
FROM inventory i
JOIN products p ON i.product_id = p.product_id
GROUP BY i.warehouse_location
ORDER BY total_value DESC;
```

### 5. Pending Purchase Orders
Monitor orders that are yet to be delivered:
```sql
SELECT po.po_id, s.supplier_name, po.order_date, 
       po.expected_delivery_date, po.status, po.total_amount,
       DATEDIFF(po.expected_delivery_date, CURDATE()) as days_until_delivery
FROM purchase_orders po
JOIN suppliers s ON po.supplier_id = s.supplier_id
WHERE po.status IN ('Ordered', 'In Transit')
ORDER BY po.expected_delivery_date ASC;
```

---

## 🏗️ Project Structure

```
inventory-db-project/
├── README.md                          # This file
├── DEPLOYMENT_GUIDE.md               # Complete deployment guide
├── .gitignore                         # Git ignore rules
├── inventoryDB-SQL.sql               # Main database script (252KB)
│
├── schema/
│   ├── 01-tables.sql                 # Table definitions
│   ├── 02-foreign-keys.sql           # Relationships
│   └── 03-seed-data.sql              # Sample data
│
├── scripts/
│   ├── setup.sql                     # Initial setup
│   ├── cleanup.sql                   # Data cleanup
│   ├── backup.sh                     # Backup script
│   └── restore.sh                    # Restore script
│
├── docs/
│   ├── database-design.md            # Design documentation
│   ├── queries.md                    # Query examples
│   ├── troubleshooting.md            # Troubleshooting guide
│   └── admin-guide.md                # Administrator guide
│
├── diagrams/
│   ├── erd.png                       # Entity Relationship Diagram
│   ├── schema-diagram.pdf            # Schema visualization
│   └── relationships.png             # Table relationships
│
└── config/
    ├── connection.example.sql        # Connection template
    └── backup-config.ini             # Backup configuration
```

---

## 🔧 Features & Capabilities

### Database Features

- **Normalization**: 3NF normalized design
- **Foreign Keys**: Complete referential integrity
- **Constraints**: NOT NULL, UNIQUE, DEFAULT values
- **Indexes**: Optimized for common queries
- **Data Types**: Appropriate types for each field
- **Timestamps**: Automatic update tracking
- **ENUMs**: Structured status values

### Data Integrity

- ✅ Product data with unique SKU codes
- ✅ Supplier contact information
- ✅ Inventory tracking with min/max levels
- ✅ Transaction audit trail
- ✅ Purchase order workflow tracking
- ✅ Cascading relationships
- ✅ Default values for common fields

### Categories Included

**Products**: Electronics, Furniture, Books, Clothing, Sports Equipment, Office Supplies, Food & Beverages, Home Appliances, Health & Beauty, Toys & Games

**Suppliers**: Locations in India, UK, USA, Canada, China, Australia, Germany, France, Singapore

**Warehouses**: Multiple distribution centers in major cities

---

## 🔐 Security Best Practices

1. **User Management**
```sql
-- Create limited-privilege user
CREATE USER 'inventory_user'@'localhost' IDENTIFIED BY 'strong_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON InventoryDB.* TO 'inventory_user'@'localhost';
FLUSH PRIVILEGES;
```

2. **Regular Backups**
```bash
mysqldump -u root -p InventoryDB > backup_$(date +%Y%m%d_%H%M%S).sql
```

3. **Access Control**
- Use strong passwords
- Limit database access by IP
- Enable SSL connections
- Audit user activities

---

## 📝 Database Relationships

```
products (1) ──────────┬─── (N) inventory
                       │
                       └─── (N) transactions
                       
suppliers (1) ──────────┬─── (N) inventory
                        │
                        └─── (N) purchase_orders

inventory (N) ───────── (1) warehouse_locations (implicit)
```

---

## 🛠️ Common Tasks

### Add New Product
```sql
INSERT INTO products (product_name, sku, category, unit_price, reorder_level, current_stock)
VALUES ('New Product', 'SKU00999', 'Electronics', 5000.00, 20, 100);
```

### Update Stock Level
```sql
UPDATE inventory
SET quantity = 500, last_updated = NOW()
WHERE product_id = 1 AND warehouse_location = 'Warehouse-A-Mumbai';
```

### Record Transaction
```sql
INSERT INTO transactions (product_id, transaction_type, quantity, unit_cost, total_value, notes)
VALUES (1, 'Sale', 50, 3237.94, 161897.00, 'Order from XYZ Corp');
```

### Create Purchase Order
```sql
INSERT INTO purchase_orders (supplier_id, expected_delivery_date, total_amount)
VALUES (1, DATE_ADD(NOW(), INTERVAL 7 DAY), 100000.00);
```

---

## 📊 Database Statistics

| Metric | Value |
|--------|-------|
| **Total Tables** | 5 |
| **Total Records** | 1,150+ |
| **Largest Table** | products (250 records) |
| **Relationships** | 8 foreign keys |
| **Database Size** | ~2MB |
| **Estimated Growth/Month** | 10-20MB |

---

## 🐛 Troubleshooting

### Issue: "Error 1046: No database selected"
```sql
USE InventoryDB;
```

### Issue: "Foreign key constraint error"
```sql
-- Check foreign key constraints
SHOW CREATE TABLE inventory\G

-- Verify referenced tables exist
SHOW TABLES;
```

### Issue: "Duplicate entry error"
```sql
-- Check for duplicates
SELECT sku, COUNT(*) FROM products GROUP BY sku HAVING COUNT(*) > 1;
```

### Issue: "Access denied"
```bash
# Verify user permissions
mysql -u root -p -e "SHOW GRANTS FOR 'inventory_user'@'localhost';"
```

For more help, see [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) or the troubleshooting section in docs.

---

## 📚 Documentation

- **[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)** - Complete deployment instructions
- **docs/database-design.md** - Detailed schema design
- **docs/queries.md** - Advanced query examples
- **docs/troubleshooting.md** - Common issues and solutions
- **docs/admin-guide.md** - Administrator guide

---

## 🔄 Git Deployment

### Push to GitHub

```bash
# Initialize repository
git init
git add .
git commit -m "Initial commit: Inventory Database v1.0.0"

# Add remote and push
git remote add origin https://github.com/your-username/inventory-db.git
git branch -M main
git push -u origin main
```

### Clone Repository

```bash
git clone https://github.com/your-username/inventory-db.git
cd inventory-db
mysql -u root -p InventoryDB < inventoryDB-SQL.sql
```

---

## 💼 Use Cases

This database is ideal for:

- **E-Commerce Systems** - Product and inventory management
- **Supply Chain Management** - Supplier and order tracking
- **Warehouse Management** - Multi-location inventory control
- **Retail Operations** - Stock tracking and transactions
- **Business Analysis** - Sales and supplier analytics
- **Learning Purpose** - Database design and SQL learning
- **Auditing** - Complete transaction history

---

## 📈 Performance Optimization

### Recommended Indexes

```sql
-- Product lookups
CREATE INDEX idx_product_category ON products(category);
CREATE INDEX idx_product_sku ON products(sku);

-- Inventory queries
CREATE INDEX idx_inventory_product ON inventory(product_id);
CREATE INDEX idx_inventory_warehouse ON inventory(warehouse_location);
CREATE INDEX idx_inventory_supplier ON inventory(supplier_id);

-- Transaction analysis
CREATE INDEX idx_transaction_date ON transactions(transaction_date);
CREATE INDEX idx_transaction_type ON transactions(transaction_type);

-- Purchase order tracking
CREATE INDEX idx_po_supplier ON purchase_orders(supplier_id);
CREATE INDEX idx_po_status ON purchase_orders(status);
```

---


