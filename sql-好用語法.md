# SQL Alter Table
## 增欄位
ALTER TABLE Customer ADD Gender char(1);
## 改欄位名
ALTER TABLE Customer CHANGE Address Addr char(50);
## 改欄位內屬性
ALTER TABLE Customer MODIFY Addr char(30);
## 刪欄位
ALTER TABLE Customer DROP Gender;

https://www.1keydata.com/tw/sql/sql-alter-table.html

Pivot
https://www.codeproject.com/Articles/232181/SQL-Pivot-with-Grand-Total-Column-and-Row
http://myericho.blogspot.com/2014/07/sql-server-pivot.html