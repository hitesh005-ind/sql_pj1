# sql_pj1

CREATE DATABASE DataDigger;
USE DataDigger;


CREATE TABLE Customers(
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(50),
    Email VARCHAR(50),
    Address VARCHAR(100)
);

INSERT INTO Customers VALUES
(1,'Alice','alice@gmail.com','Ahmedabad'),
(2,'Bob','bob@gmail.com','Delhi'),
(3,'John','john@gmail.com','Mumbai'),
(4,'Emma','emma@gmail.com','Pune'),
(5,'David','david@gmail.com','Surat');

SELECT * FROM Customers;

UPDATE Customers
SET Address='Bangalore'
WHERE CustomerID=1;

DELETE FROM Customers
WHERE CustomerID=5;

SELECT * FROM Customers
WHERE Name='Alice';


CREATE TABLE Orders(
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10,2),
    FOREIGN KEY(CustomerID) REFERENCES Customers(CustomerID)
);

INSERT INTO Orders VALUES
(101,1,'2024-06-01',1500),
(102,2,'2024-06-10',2500),
(103,1,'2024-06-15',1200),
(104,3,'2024-06-20',4000),
(105,4,'2024-06-25',3000);

SELECT * FROM Orders
WHERE CustomerID=1;

UPDATE Orders
SET TotalAmount=1800
WHERE OrderID=101;

DELETE FROM Orders
WHERE OrderID=105;

SELECT * FROM Orders
WHERE OrderDate >= DATE_SUB(CURDATE(),INTERVAL 30 DAY);

SELECT MAX(TotalAmount),MIN(TotalAmount),AVG(TotalAmount)
FROM Orders;


CREATE TABLE Products(
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(50),
    Price DECIMAL(10,2),
    Stock INT
);

INSERT INTO Products VALUES
(1,'Laptop',50000,10),
(2,'Mobile',20000,15),
(3,'Headphones',1000,20),
(4,'Keyboard',800,25),
(5,'Mouse',500,30);

SELECT * FROM Products
ORDER BY Price DESC;

UPDATE Products
SET Price=22000
WHERE ProductID=2;

DELETE FROM Products
WHERE Stock=0;

SELECT * FROM Products
WHERE Price BETWEEN 500 AND 2000;

SELECT MAX(Price) AS Costliest,
       MIN(Price) AS Cheapest
FROM Products;

-- 4. ORDERDETAILS
CREATE TABLE OrderDetails(
    OrderDetailID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    Quantity INT,
    SubTotal DECIMAL(10,2),
    FOREIGN KEY(OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY(ProductID) REFERENCES Products(ProductID)
);

INSERT INTO OrderDetails VALUES
(1,101,1,1,50000),
(2,102,2,1,20000),
(3,103,3,2,2000),
(4,104,1,1,50000),
(5,101,4,3,2400);

SELECT * FROM OrderDetails
WHERE OrderID=101;

SELECT SUM(SubTotal) AS TotalRevenue
FROM OrderDetails;

SELECT ProductID, SUM(Quantity) AS TotalSold
FROM OrderDetails
