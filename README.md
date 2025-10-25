# veri-taban-5.-hafta<img width="1920" height="1080" alt="aaaaaaaaaaaaaaaaaaaaaaaaa" src="https://github.com/user-attachments/assets/00cad898-94f8-4aa0-8995-bdd5393697e7" />

use bakkal;

go 

create table Customers(
customer_id int primary key,
other_details nchar)

create table FinancialServices(
financial_services_id int primary key,
customer_id int,
other_details nchar)

create table Orders(
order_id int primary key,
customer_id int,
order_date date,
order_value int,
other_details nchar)

create table Products(
produckt_id int primary key,
product_name nchar,
product_description nchar,
other_details nchar)

create table Procurement(
procurement_id int primary key,
procurement_details nchar)

create table Warehouses(
warehouse_id int primary key,
warehouse_details nchar)

create table Orders_Products(
order_id int primary key,
product_id int,
quantitiy int)

create table ProductsProcurement(
product_id int primary key,
procurement_id int)

create table ProcurementsDeliveredToWarehouses(
procurement_id int primary key,
warehouse_id int,
date_of_delivery date,
other_details nchar)








use bakkal;

go


insert into FinancialServices (financial_services_id,other_details) values(1,'A');
insert into Orders (order_id,customer_id,order_date,order_value,other_details) values(2,3,'17',1000,null);
insert into Products (produckt_id,product_name,product_description,other_details) values(5,'B','a','f');
insert into Procurement (procurement_id,procurement_details) values(7,'s');
insert into Warehouses (warehouse_id,warehouse_details) values(5001,'g');
insert into Orders_Products (order_id,product_id,quantitiy) values(71,5,1);
insert into ProductsProcurement (product_id,procurement_id) values(5,7);
insert into ProcurementsDeliveredToWarehouses (procurement_id,warehouse_id,date_of_delivery,other_details) values(7,5001,'20',null);




