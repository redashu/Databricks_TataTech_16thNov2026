# Databricks_TataTech_16thNov2026

### databricks refresher 

<img src="rev1.png">

### Understanding SDP 

<img src="sdp1.png">

### databricks lakeflow connectors 

<img src="conn1.png">

### External database as data source to databricks tables 

<img src="conn2.png">

### building custom connectors -- in databricks lakeflow connectors

<img src="conn3.png">

### using MYSQL db for data ingestion 

<img src="conn4.png">

### checking on db -- creating some data 

```
[root@ip-172-31-37-72 ~]# mariadb --ssl  -u tatauser -P 3306 -h tata-db.mysql.database.azure.com  -p 
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 14
Server version: 8.4.11-azure Source distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> 
MySQL [(none)]> 
MySQL [(none)]> SHOW VARIABLES LIKE 'binlog_row_image';
+------------------+-------+
| Variable_name    | Value |
+------------------+-------+
| binlog_row_image | FULL  |
+------------------+-------+
1 row in set (0.012 sec)


===>

CREATE DATABASE lakeflow_demo;

USE lakeflow_demo;

===> create customer table 

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    city VARCHAR(50),
    email VARCHAR(100),
    customer_status VARCHAR(20),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP
);

==> order table 

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    product_name VARCHAR(100),
    quantity INT,
    order_amount DECIMAL(10,2),
    order_status VARCHAR(30),
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP
);

===> inserting some records

INSERT INTO customers VALUES
(1, 'Amit Sharma', 'Jaipur', 'amit@example.com', 'Active', NOW()),
(2, 'Priya Singh', 'Delhi', 'priya@example.com', 'Active', NOW()),
(3, 'Rahul Verma', 'Mumbai', 'rahul@example.com', 'Active', NOW()),
(4, 'Neha Gupta', 'Pune', 'neha@example.com', 'Inactive', NOW()),
(5, 'Vikas Kumar', 'Jaipur', 'vikas@example.com', 'Active', NOW());

INSERT INTO orders
(order_id, customer_id, product_name, quantity, order_amount, order_status)
VALUES
(101, 1, 'Laptop', 1, 65000, 'Completed'),
(102, 2, 'Mobile', 2, 40000, 'Pending'),
(103, 3, 'Monitor', 1, 15000, 'Completed'),
(104, 1, 'Keyboard', 2, 3000, 'Shipped'),
(105, 5, 'Mouse', 3, 1500, 'Pending');

===> create some user with permission to give databricks 

CREATE USER 'lakeflow_cdc'@'%'
IDENTIFIED WITH caching_sha2_password BY 'sdfdsf@12345';


GRANT REPLICATION SLAVE, REPLICATION CLIENT
ON *.* TO 'lakeflow_cdc'@'%';

GRANT SELECT
ON mysql.user TO 'lakeflow_cdc'@'%';

GRANT SELECT
ON lakeflow_demo.* TO 'lakeflow_cdc'@'%';

FLUSH PRIVILEGES;