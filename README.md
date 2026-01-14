# HR-sales-case-study

CREATE DATABASE HR;
USE HR;

CREATE TABLE Employees (
    emp_id INT,
    emp_name VARCHAR(50),
    department VARCHAR(30),
    manager_id INT,
    salary INT,
    joining_date DATE
);

INSERT INTO Employees VALUES
(1,'Ravi','IT',3,70000,'2021-01-10'),
(2,'Anita','HR',4,50000,'2020-05-12'),
(3,'Suresh','IT',NULL,120000,'2018-03-01'),
(4,'Meena','HR',NULL,90000,'2017-07-20'),
(5,'Kiran','Sales',6,60000,'2021-09-15'),
(6,'Arjun','Sales',NULL,100000,'2016-11-10'),
(7,'Pooja','IT',3,65000,'2022-02-01'),
(8,'Rahul','Sales',6,55000,'2023-01-10');

CREATE TABLE Orders (
    order_id INT,
    emp_id INT,
    order_amount INT,
    order_date DATE
);
INSERT INTO Orders VALUES
(101,5,40000,'2023-01-05'),
(102,5,25000,'2023-02-10'),
(103,6,70000,'2023-01-15'),
(104,7,15000,'2023-03-12'),
(105,8,30000,'2023-02-25'),
(106,6,50000,'2023-03-05'),
(107,7,20000,'2023-04-10');



