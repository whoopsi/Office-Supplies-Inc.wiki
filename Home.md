# Welcome to the Office-Supplies-Inc wiki!

## Entity Definition:

Customer:  People who buy the products of Office Supplies Inc. (OSI).
Order:  Every time customer buys products, the order is generated. Items are included in orders.
Item:  products for sale.
Sales_rep: Sales representative represent Office Supplies Inc. (OSI) to sell products to customer and they take orders.
Employee: People who work for Office Supplies Inc. (OSI).
Driver: They drive trucks to deliver products.
Truck: They are used for delivery.

# Relational Schema
Customer(CUS_NUM,cus_name,cus_phone,billing_street,billing_city,billing_state,billing_zip,contact_ lname,contact_fname,contact_contact_phone)

Orders(ORDER_NUM,cus_num,vehicle_num,em_id,shipping¬¬¬¬_street,shipping_city,shipping¬_state, shipping¬_zip,order_date, shipping_date, delivery_date)

Item( ITEM_CODE,unit_price,description,in_stock_quantity)

Line(ITEM_CODE,ORDER_NUM,line_quantity,line_price)

Employee(EM_ID,ssn,em_lname,em_fname,salary, em_phone,em_street,em_city,em_state,em_zip)
Driver(EM_ID,vehicle_num,driver_license_num, driver_license _expire_date)

Sales Rep(EM_ID,commission)

Truck(VEHICLE_NUM, truck_license_num,truck_license_expire_date,inspection_date)

CODE for Creating Table
//Customer(CREATED,INSERTED)
CREATE TABLE CUSTOMER(
CUS_NUM CHAR(5) PRIMARY KEY, 
cus_name VARCHAR(35) NOT NULL,
billing_street VARCHAR(50) NOT NULL,
billing_city VARCHAR(20) NOT NULL,
billing_state CHAR(2) NOT NULL,
billing_zip CHAR(5) NOT NULL,
contact_lname VARCHAR(25) NOT NULL,
contact_fname VARCHAR(25) NOT NULL,
contact_phone CHAR(10) NOT NULL,
CONSTRAINT billing_scsz UNIQUE(billing_street,billing_city,billing_state,billing_zip));

//EMPLOYEE(CREATED,INSERTED)
CREATE TABLE EMPLOYEE(
EM_ID CHAR(10) PRIMARY KEY,
SSN CHAR(9) NOT NULL UNIQUE,
EM_LNAME VARCHAR(25) NOT NULL,
EM_FNAME VARCHAR(25) NOT NULL,
SALARY NUMBER(10,2)  NOT NULL,
EM_PHONE CHAR(10)    NOT NULL,
EM_STREET VARCHAR(50) NOT NULL,
EM_CITY VARCHAR(50) NOT NULL,
EM_STATE CHAR(2) NOT NULL,
EM_ZIP CHAR(5)  NOT NULL   );

//TRUCK(CREATED,INSERTED)
CREATE TABLE TRUCK(
VEHICLE_NUM CHAR(17) PRIMARY KEY,
TRUCK_LICENSE_NUM CHAR(7) NOT NULL,
TRUCK_LICENSE_EXPIRE_DATE DATE NOT NULL,
INSPECTATION_DATE DATE NOT NULL);

//ORDERS(CREATED,INSERTED)
CREATE TABLE ORDERS (
ORDER_NUM CHAR£¨5£©NOT NULL,
CUS_NUM   CHAR£¨5£©NOT NULL,
VEHICLE_NUM CHAR(17) NOT NULL,
EM_ID CHAR(10) NOT NULL,
SHIPPING_STREET VARCHAR(50),
SHIPPING_CITY VARCHAR(50),
SHIPPING_STATE CHAR(2),
SHIPPING_ZIP CHAR(5),
ORDER_DATE DATE NOT NULL,
SHIPPING_DATE DATE,
DELIVERY_DATE DATE,
PRIMARY KEY(ORDER_NUM),
FOREIGN KEY(CUS_NUM)REFERENCES CUSTOMER(CUS_NUM),
FOREIGN KEY(VEHICLE_NUM) REFERENCES TRUCK(VEHICLE_NUM),
FOREIGN KEY(EM_ID) REFERENCES EMPLOYEE(EM_ID) );

//ITEM (CREATED,INSERTED)
CREATE TABLE ITEM(
ITEM_CODE CHAR(5) PRIMARY KEY,
UNIT_PRICE NUMBER (10,2) NOT NULL,
DESCRIPTION VARCHAR(35) NOT NULL,
IN_STOCK_QUANTITY NUMBER(8) NOT NULL);

//LINE (CREATED)
CREATE TABLE LINE(
ITEM_CODE CHAR(5) NOT NULL,
ORDER_NUM CHAR(5) NOT NULL,
LINE_QUANTITY NUMBER(7) NOT NULL,
LINE_PRICE NUMBER(10,2) NOT NULL,
PRIMARY KEY(ITEM_CODE,ORDER_NUM),
FOREIGN KEY(ITEM_CODE) REFERENCES ITEM(ITEM_CODE),
FOREIGN KEY(ORDER_NUM) REFERENCES ORDERS(ORDER_NUM));

//DRIVER (CREATED,INSERTED)
CREATE TABLE DRIVER(
EM_ID CHAR(10) NOT NULL,
VEHICLE_NUM CHAR(17) NOT NULL,
DRIVER_LICENSE_NUM CHAR(8) NOT NULL,
DRIVER_LICENSE_EXPIRE_DATE DATE NOT NULL,
PRIMARY KEY(EM_ID),
FOREIGN KEY(EM_ID) REFERENCES EMPLOYEE(EM_ID),
FOREIGN KEY(VEHICLE_NUM) REFERENCES TRUCK(VEHICLE_NUM));

//SALES_REP (CREATED,INSERTED)
CREATE TABLE SALES_REP(
EM_ID CHAR(10) NOT NULL,
COMMISSION NUMBER(10,2) NOT NULL,
PRIMARY KEY (EM_ID),
FOREIGN KEY (EM_ID)REFEREMCES EMPLOYEE(EM_ID));






