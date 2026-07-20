# Database Schema

## Customers

| Column | Data Type | Description |
|---------|-----------|-------------|
| customer_id | INT | Unique customer ID |
| customer_name | VARCHAR(100) | Customer name |
| city | VARCHAR(50) | Customer city |
| email | VARCHAR(100) | Customer email |

---

## Products

| Column | Data Type | Description |
|---------|-----------|-------------|
| product_id | INT | Unique product ID |
| product_name | VARCHAR(100) | Product name |
| category | VARCHAR(50) | Product category |
| price | DECIMAL(10,2) | Product price |

---

## Orders

| Column | Data Type | Description |
|---------|-----------|-------------|
| order_id | INT | Unique order ID |
| customer_id | INT | Customer ID (Foreign Key) |
| order_date | DATE | Order date |

---

## Order_Items

| Column | Data Type | Description |
|---------|-----------|-------------|
| order_item_id | INT | Unique order item ID |
| order_id | INT | Order ID (Foreign Key) |
| product_id | INT | Product ID (Foreign Key) |
| quantity | INT | Quantity ordered |

---

## Table Relationships

Customers
    │
    │
 Orders
    │
    │
Order_Items
    │
    │
 Products
