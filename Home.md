Welcome to the grocery-store wiki!

First set up your database server. In this case mysql database server. Note down the username and password. I have kept root for both. Now create Database ecommerce and tables. Please follow the below order while creating database.

**************************************************************************************************************************
create database ecommerce;

use database ecommerce;

    create table Accounts (
        User_Name varchar(20) not null,
        Active bit not null,
        Password varchar(20) not null,
        User_Role varchar(20) not null,
        primary key (User_Name)
    );

    create table Order_Details (
        ID varchar(50) not null,
        Amount double precision not null,
        Price double precision not null,
        Quanity integer not null,
        ORDER_ID varchar(50) not null,
        PRODUCT_ID varchar(20) not null,
        primary key (ID)
    );

    create table Orders (
        ID varchar(50) not null,
        Amount double precision not null,
        Customer_Address varchar(255) not null,
        Customer_Email varchar(128) not null,
        Customer_Name varchar(255) not null,
        Customer_Phone varchar(128) not null,
        Order_Date datetime not null,
        Order_Num integer not null,
        primary key (ID)
    );

    create table Products (
        Code varchar(20) not null,
        Create_Date datetime not null,
        Image longblob,
        Name varchar(255) not null,
        Price double precision not null,
        primary key (Code)
    );

    alter table Orders
        add constraint UK_sxhpvsj665kmi4f7jdu9d2791  unique (Order_Num);

    alter table Order_Details
        add constraint ORDER_DETAIL_ORD_FK
        foreign key (ORDER_ID)
        references Orders (ID);

    alter table Order_Details
        add constraint ORDER_DETAIL_PROD_FK
        foreign key (PRODUCT_ID)
        references Products (Code);

---------------------------------------
insert into Accounts (USER_NAME, ACTIVE, PASSWORD, USER_ROLE)
values ('user1', 1, '123', 'EMPLOYEE');

insert into Accounts (USER_NAME, ACTIVE, PASSWORD, USER_ROLE)
values ('manager1', 1, '123', 'MANAGER');

----------------
insert into products (CODE, NAME, PRICE, CREATE_DATE)
values ('P001', 'Rajma', 100, current_timestamp() );

insert into products (CODE, NAME, PRICE, CREATE_DATE)
values ('P002', 'Dal', 50, current_timestamp() );

insert into products (CODE, NAME, PRICE, CREATE_DATE)
values ('P003', 'Chicken legs', 120, current_timestamp() );

insert into products (CODE, NAME, PRICE, CREATE_DATE)
values ('P004', 'Biryani', 120, current_timestamp() );

insert into products (CODE, NAME, PRICE, CREATE_DATE)
values ('P005', 'Curry', 110, current_timestamp() );
**************************************************************************************************************************

This was the initial set up for database.
Please verify that your database server is running each time you run your application.

Simple rule to verify is by firing select query in the database workspace.

Clone the code repostiory and follow the Readme steps.
You should start application in no time.

Cheers.