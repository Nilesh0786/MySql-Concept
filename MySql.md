MySql 

mysql> **Create database Sistec;**

Query OK, 1 row affected (0.055 sec)



mysql> Show databases;

+--------------------+

| Database           |

+--------------------+

| information\_schema |

| mysql              |

| performance\_schema |

| sistec             |

| sys                |

| world              |

+--------------------+

6 rows in set (0.057 sec)



mysql> **Create database Manit;**

Query OK, 1 row affected (0.106 sec)



mysql> Show databases;

+--------------------+

| Database           |

+--------------------+

| information\_schema |

| manit              |

| mysql              |

| performance\_schema |

| sistec             |

| sys                |

| world              |

+--------------------+

7 rows in set (0.009 sec)



mysql> **use Sistec;**

Database changed

mysql> **Create table admission ()**

&#x20;

mysql> **Create table admission(Sid int, name varchar(10),city varchar(10),branch char(8),mobile char(10));**

Query OK, 0 rows affected (0.150 sec)



mysql> **show tables;**

+------------------+

| Tables\_in\_sistec |

+------------------+

| admission        |

+------------------+

1 row in set (0.019 sec)



mysql> **DESC admission;**

+--------+-------------+------+-----+---------+-------+

| Field  | Type        | Null | Key | Default | Extra |

+--------+-------------+------+-----+---------+-------+

| Sid    | int         | YES  |     | NULL    |       |

| name   | varchar(10) | YES  |     | NULL    |       |

| city   | varchar(10) | YES  |     | NULL    |       |

| branch | char(8)     | YES  |     | NULL    |       |

| mobile | char(10)    | YES  |     | NULL    |       |

+--------+-------------+------+-----+---------+-------+

5 rows in set (0.022 sec)



mysql> **create table account(Sid int, amount float, Pmode varchar(10),payon date);**

Query OK, 0 rows affected (0.126 sec)



mysql> **show tables;**

+------------------+

| Tables\_in\_sistec |

+------------------+

| account          |

| admission        |

+------------------+

2 rows in set (0.013 sec)



mysql> **show tables;**

+------------------+

| Tables\_in\_sistec |

+------------------+

| account          |

| admission        |

+------------------+

2 rows in set (0.010 sec)



mysql> **DESC admission;**

+--------+-------------+------+-----+---------+-------+

| Field  | Type        | Null | Key | Default | Extra |

+--------+-------------+------+-----+---------+-------+

| Sid    | int         | YES  |     | NULL    |       |

| name   | varchar(10) | YES  |     | NULL    |       |

| city   | varchar(10) | YES  |     | NULL    |       |

| branch | char(8)     | YES  |     | NULL    |       |

| mobile | char(10)    | YES  |     | NULL    |       |

+--------+-------------+------+-----+---------+-------+

5 rows in set (0.015 sec)



mysql> **DESC account;**

+--------+-------------+------+-----+---------+-------+

| Field  | Type        | Null | Key | Default | Extra |

+--------+-------------+------+-----+---------+-------+

| Sid    | int         | YES  |     | NULL    |       |

| amount | float       | YES  |     | NULL    |       |

| Pmode  | varchar(10) | YES  |     | NULL    |       |

| payon  | date        | YES  |     | NULL    |       |

+--------+-------------+------+-----+---------+-------+

4 rows in set (0.015 sec)



mysql> **show create table account;**

+---------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

| Table   | Create Table                                                                                                                                                                                                         |

+---------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

| account | CREATE TABLE `account` (

&#x20; `Sid` int DEFAULT NULL,

&#x20; `amount` float DEFAULT NULL,

&#x20; `Pmode` varchar(10) DEFAULT NULL,

&#x20; `payon` date DEFAULT NULL

) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci |

+---------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

1 row in set (0.059 sec)



mysql> **show create table admission;**

+-----------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

| Table     | Create Table                                                                                                                                                                                                                                                    |

+-----------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

| admission | CREATE TABLE `admission` (

&#x20; `Sid` int DEFAULT NULL,

&#x20; `name` varchar(10) DEFAULT NULL,

&#x20; `city` varchar(10) DEFAULT NULL,

&#x20; `branch` char(8) DEFAULT NULL,

&#x20; `mobile` char(10) DEFAULT NULL

) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci |

+-----------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

1 row in set (0.011 sec)



mysql> **insert into admission values(1,'Nilesh','Bhopal','CSE','1234567890');**

Query OK, 1 row affected (0.019 sec)



mysql> **DESC admission;**

+--------+-------------+------+-----+---------+-------+

| Field  | Type        | Null | Key | Default | Extra |

+--------+-------------+------+-----+---------+-------+

| Sid    | int         | YES  |     | NULL    |       |

| name   | varchar(10) | YES  |     | NULL    |       |

| city   | varchar(10) | YES  |     | NULL    |       |

| branch | char(8)     | YES  |     | NULL    |       |

| mobile | char(10)    | YES  |     | NULL    |       |

+--------+-------------+------+-----+---------+-------+

5 rows in set (0.015 sec)



mysql> **SELECT \* FROM admission;**

+------+--------+--------+--------+------------+

| Sid  | name   | city   | branch | mobile     |

+------+--------+--------+--------+------------+

|    1 | Nilesh | Bhopal | CSE    | 1234567890 |

+------+--------+--------+--------+------------+

1 row in set (0.008 sec)



mysql> **insert into admission values(2,'Raj','Bhopal','CE','123400000');**

Query OK, 1 row affected (0.020 sec)



mysql> **insert into admission values(3,'Ravi','Bhojpal','CE','123400000');**

Query OK, 1 row affected (0.018 sec)



mysql> **insert into admission values(4,'Pankaj','Sehore','Ec','333333333');**

Query OK, 1 row affected (0.048 sec)



mysql> **SELECT \* FROM admission;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CE     | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

+------+--------+---------+--------+------------+

4 rows in set (0.004 sec)



mysql> **insert into admission values(1,'Raju','Bhopal','CIVIl','000000000');**

Query OK, 1 row affected (0.036 sec)



mysql> **SELECT \* FROM admission;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CE     | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

|    1 | Raju   | Bhopal  | CIVIl  | 000000000  |

+------+--------+---------+--------+------------+

5 rows in set (0.005 sec)



mysql> **insert into admission values(1,'Pushpa','Ghar','CSE','1234567890');**

Query OK, 1 row affected (0.028 sec)



mysql> **SELECT \* FROM admission;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CE     | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

|    1 | Raju   | Bhopal  | CIVIl  | 000000000  |

|    1 | Pushpa | Ghar    | CSE    | 1234567890 |

+------+--------+---------+--------+------------+

6 rows in set (0.004 sec)



mysql> **select \* from admission where branch = 'CSE';**

+------+--------+--------+--------+------------+

| Sid  | name   | city   | branch | mobile     |

+------+--------+--------+--------+------------+

|    1 | Nilesh | Bhopal | CSE    | 1234567890 |

|    1 | Pushpa | Ghar   | CSE    | 1234567890 |

+------+--------+--------+--------+------------+

2 rows in set (0.008 sec)



mysql> **select \* from admission where city = 'Bhopal';**

+------+--------+--------+--------+------------+

| Sid  | name   | city   | branch | mobile     |

+------+--------+--------+--------+------------+

|    1 | Nilesh | Bhopal | CSE    | 1234567890 |

|    2 | Raj    | Bhopal | CE     | 123400000  |

|    1 | Raju   | Bhopal | CIVIl  | 000000000  |

+------+--------+--------+--------+------------+

3 rows in set (0.005 sec)



mysql> **select \* from admission where name = 'Raj';**

+------+------+--------+--------+-----------+

| Sid  | name | city   | branch | mobile    |

+------+------+--------+--------+-----------+

|    2 | Raj  | Bhopal | CE     | 123400000 |

+------+------+--------+--------+-----------+

1 row in set (0.006 sec)



mysql> **select \* from admission where mobile = '1234567890';**

+------+--------+--------+--------+------------+

| Sid  | name   | city   | branch | mobile     |

+------+--------+--------+--------+------------+

|    1 | Nilesh | Bhopal | CSE    | 1234567890 |

|    1 | Pushpa | Ghar   | CSE    | 1234567890 |

+------+--------+--------+--------+------------+

2 rows in set (0.005 sec)



mysql> **select \* from admission where branch = 'CSE' and city = 'Bhopal';**

+------+--------+--------+--------+------------+

| Sid  | name   | city   | branch | mobile     |

+------+--------+--------+--------+------------+

|    1 | Nilesh | Bhopal | CSE    | 1234567890 |

+------+--------+--------+--------+------------+

1 row in set (0.007 sec)





mysql> **select \* from admission where branch = 'CSE' and city = 'Bhopal';**

+------+--------+--------+--------+------------+

| Sid  | name   | city   | branch | mobile     |

+------+--------+--------+--------+------------+

|    1 | Nilesh | Bhopal | CSE    | 1234567890 |

+------+--------+--------+--------+------------+

1 row in set (0.005 sec)



mysql> **select \* from admission where branch = 'CSE' or city = 'Bhopal';**

+------+--------+--------+--------+------------+

| Sid  | name   | city   | branch | mobile     |

+------+--------+--------+--------+------------+

|    1 | Nilesh | Bhopal | CSE    | 1234567890 |

|    2 | Raj    | Bhopal | CE     | 123400000  |

|    1 | Raju   | Bhopal | CIVIl  | 000000000  |

|    1 | Pushpa | Ghar   | CSE    | 1234567890 |

+------+--------+--------+--------+------------+

4 rows in set (0.006 sec)



mysql> **insert into account set sid=1,amount =5000,pmode ='online',payon='2026-12-16';**

Query OK, 1 row affected (0.035 sec)



mysql> select \* from account;

+------+--------+--------+------------+

| Sid  | amount | Pmode  | payon      |

+------+--------+--------+------------+

|    1 |   5000 | online | 2026-12-16 |

+------+--------+--------+------------+

1 row in set (0.004 sec)



**mysql> insert into account set sid=2,amount =5000,pmode ='online',payon=now();**

Query OK, 1 row affected, 1 warning (0.031 sec)



mysql> **select \* from account;**

+------+--------+--------+------------+

| Sid  | amount | Pmode  | payon      |

+------+--------+--------+------------+

|    1 |   5000 | online | 2026-12-16 |

|    2 |   5000 | online | 2026-12-16 |

+------+--------+--------+------------+

2 rows in set (0.005 sec)



mysql> **insert into account set sid=1,amount =5000,pmode ='online',payon=current\_timestamp;**

Query OK, 1 row affected, 1 warning (0.029 sec)



mysql> **select \* from account;**

+------+--------+--------+------------+

| Sid  | amount | Pmode  | payon      |

+------+--------+--------+------------+

|    1 |   5000 | online | 2026-12-16 |

|    2 |   5000 | online | 2026-12-16 |

|    1 |   5000 | online | 2026-12-16 |

+------+--------+--------+------------+

3 rows in set (0.004 sec)



mysql> **insert into account set sid=1,amount =5000,pmode ='online',payon=sysdate();**

Query OK, 1 row affected, 1 warning (0.038 sec)



mysql> **select \* from account;**

+------+--------+--------+------------+

| Sid  | amount | Pmode  | payon      |

+------+--------+--------+------------+

|    1 |   5000 | online | 2026-12-16 |

|    2 |   5000 | online | 2026-12-16 |

|    1 |   5000 | online | 2026-12-16 |

|    1 |   5000 | online | 2026-12-16 |

+------+--------+--------+------------+

4 rows in set (0.004 sec)



mysql> **insert into admission set sid=10,name='Prince',city='bhopal',branch=null;**

Query OK, 1 row affected (0.034 sec)



mysql> **select \* from admission;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CE     | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

|    1 | Raju   | Bhopal  | CIVIl  | 000000000  |

|    1 | Pushpa | Ghar    | CSE    | 1234567890 |

|   10 | Prince | bhopal  | NULL   | NULL       |

+------+--------+---------+--------+------------+

7 rows in set (0.005 sec)



mysql> select \* from admission where branch = null;

Empty set (0.006 sec)



mysql> **select \* from admission where branch is null;**

+------+--------+--------+--------+--------+

| Sid  | name   | city   | branch | mobile |

+------+--------+--------+--------+--------+

|   10 | Prince | bhopal | NULL   | NULL   |

+------+--------+--------+--------+--------+

1 row in set (0.004 sec)



mysql> **select \* from admission ;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CE     | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

|    1 | Raju   | Bhopal  | CIVIl  | 000000000  |

|    1 | Pushpa | Ghar    | CSE    | 1234567890 |

|   10 | Prince | bhopal  | NULL   | NULL       |

+------+--------+---------+--------+------------+

7 rows in set (0.006 sec)



mysql> **update admission set  branch = 'CSE' where sid=3;**

Query OK, 1 row affected (0.033 sec)

Rows matched: 1  Changed: 1  Warnings: 0



mysql> **select \* from admission ;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CSE    | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

|    1 | Raju   | Bhopal  | CIVIl  | 000000000  |

|    1 | Pushpa | Ghar    | CSE    | 1234567890 |

|   10 | Prince | bhopal  | NULL   | NULL       |

+------+--------+---------+--------+------------+

7 rows in set (0.004 sec)



mysql> update admission set  sid = 5 where name ='Raju';

Query OK, 1 row affected (0.030 sec)

Rows matched: 1  Changed: 1  Warnings: 0



mysql> **select \* from admission ;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CSE    | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

|    5 | Raju   | Bhopal  | CIVIl  | 000000000  |

|    1 | Pushpa | Ghar    | CSE    | 1234567890 |

|   10 | Prince | bhopal  | NULL   | NULL       |

+------+--------+---------+--------+------------+

7 rows in set (0.005 sec)



mysql> **update admission set  sid = 6 where name ='pushpa';**

Query OK, 1 row affected (0.032 sec)

Rows matched: 1  Changed: 1  Warnings: 0



mysql> **select \* from admission ;**

+------+--------+---------+--------+------------+

| Sid  | name   | city    | branch | mobile     |

+------+--------+---------+--------+------------+

|    1 | Nilesh | Bhopal  | CSE    | 1234567890 |

|    2 | Raj    | Bhopal  | CE     | 123400000  |

|    3 | Ravi   | Bhojpal | CSE    | 123400000  |

|    4 | Pankaj | Sehore  | Ec     | 333333333  |

|    5 | Raju   | Bhopal  | CIVIl  | 000000000  |

|    6 | Pushpa | Ghar    | CSE    | 1234567890 |

|   10 | Prince | bhopal  | NULL   | NULL       |

+------+--------+---------+--------+------------+

7 rows in set (0.004 sec)



mysql> **update admission set  name = 'pushparaj' where sid=6;**

Query OK, 1 row affected (0.036 sec)

Rows matched: 1  Changed: 1  Warnings: 0



mysql> **select \* from admission ;**

+------+-----------+---------+--------+------------+

| Sid  | name      | city    | branch | mobile     |

+------+-----------+---------+--------+------------+

|    1 | Nilesh    | Bhopal  | CSE    | 1234567890 |

|    2 | Raj       | Bhopal  | CE     | 123400000  |

|    3 | Ravi      | Bhojpal | CSE    | 123400000  |

|    4 | Pankaj    | Sehore  | Ec     | 333333333  |

|    5 | Raju      | Bhopal  | CIVIl  | 000000000  |

|    6 | pushparaj | Ghar    | CSE    | 1234567890 |

|   10 | Prince    | bhopal  | NULL   | NULL       |

+------+-----------+---------+--------+------------+

7 rows in set (0.005 sec)



mysql> **update admission set  name = 'rajshree' where sid=2;**

Query OK, 1 row affected (0.033 sec)

Rows matched: 1  Changed: 1  Warnings: 0



mysql> **delete from admission where sid = 6 ;**

Query OK, 1 row affected (0.059 sec)



mysql> **select \* from admission ;**

+------+----------+---------+--------+------------+

| Sid  | name     | city    | branch | mobile     |

+------+----------+---------+--------+------------+

|    1 | Nilesh   | Bhopal  | CSE    | 1234567890 |

|    2 | rajshree | Bhopal  | CE     | 123400000  |

|    3 | Ravi     | Bhojpal | CSE    | 123400000  |

|    4 | Pankaj   | Sehore  | Ec     | 333333333  |

|    5 | Raju     | Bhopal  | CIVIl  | 000000000  |

|   10 | Prince   | bhopal  | NULL   | NULL       |

+------+----------+---------+--------+------------+

6 rows in set (0.004 sec)



mysql> **desc admission;**

+--------+-------------+------+-----+---------+-------+

| Field  | Type        | Null | Key | Default | Extra |

+--------+-------------+------+-----+---------+-------+

| Sid    | int         | YES  |     | NULL    |       |

| name   | varchar(10) | YES  |     | NULL    |       |

| city   | varchar(10) | YES  |     | NULL    |       |

| branch | char(8)     | YES  |     | NULL    |       |

| mobile | char(10)    | YES  |     | NULL    |       |

+--------+-------------+------+-----+---------+-------+

5 rows in set (0.021 sec)



mysql> insert into admission set sid=11,name='Ram Vilash Paswan',city='bhopal',branch=null;

ERROR 1406 (22001): Data too long for column 'name' at row 1

mysql> **alter table admission modify name varchar(20);**

Query OK, 0 rows affected (0.067 sec)

Records: 0  Duplicates: 0  Warnings: 0



mysql> **insert into admission set sid=11,name='Ram Vilash Paswan',city='bhopal',branch=null;**

Query OK, 1 row affected (0.031 sec)



mysql> **desc admission;**

+--------+-------------+------+-----+---------+-------+

| Field  | Type        | Null | Key | Default | Extra |

+--------+-------------+------+-----+---------+-------+

| Sid    | int         | YES  |     | NULL    |       |

| name   | varchar(20) | YES  |     | NULL    |       |

| city   | varchar(10) | YES  |     | NULL    |       |

| branch | char(8)     | YES  |     | NULL    |       |

| mobile | char(10)    | YES  |     | NULL    |       |

+--------+-------------+------+-----+---------+-------+

5 rows in set (0.013 sec)





mysql> **select \* from admission** ;

+------+-------------------+---------+--------+------------+

| Sid  | name              | city    | branch | mobile     |

+------+-------------------+---------+--------+------------+

|    1 | Nilesh            | Bhopal  | CSE    | 1234567890 |

|    2 | rajshree          | Bhopal  | CE     | 123400000  |

|    3 | Ravi              | Bhojpal | CSE    | 123400000  |

|    4 | Pankaj            | Sehore  | Ec     | 333333333  |

|    5 | Raju              | Bhopal  | CIVIl  | 000000000  |

|   10 | Prince            | bhopal  | NULL   | NULL       |

|   11 | Ram Vilash Paswan | bhopal  | NULL   | NULL       |

+------+-------------------+---------+--------+------------+

7 rows in set (0.004 sec)



mysql> **update admission set  name = 'rajshree paanmasala' where sid=2;**

Query OK, 1 row affected (0.096 sec)

Rows matched: 1  Changed: 1  Warnings: 0



mysql> **select \* from admission ;**

+------+---------------------+---------+--------+------------+

| Sid  | name                | city    | branch | mobile     |

+------+---------------------+---------+--------+------------+

|    1 | Nilesh              | Bhopal  | CSE    | 1234567890 |

|    2 | rajshree paanmasala | Bhopal  | CE     | 123400000  |

|    3 | Ravi                | Bhojpal | CSE    | 123400000  |

|    4 | Pankaj              | Sehore  | Ec     | 333333333  |

|    5 | Raju                | Bhopal  | CIVIl  | 000000000  |

|   10 | Prince              | bhopal  | NULL   | NULL       |

|   11 | Ram Vilash Paswan   | bhopal  | NULL   | NULL       |

+------+---------------------+---------+--------+------------+

7 rows in set (0.004 sec)



mysql> **alter table admission add aadhar char(20);**

Query OK, 0 rows affected (0.141 sec)

Records: 0  Duplicates: 0  Warnings: 0



mysql> **select \* from admission ;**

+------+---------------------+---------+--------+------------+--------+

| Sid  | name                | city    | branch | mobile     | aadhar |

+------+---------------------+---------+--------+------------+--------+

|    1 | Nilesh              | Bhopal  | CSE    | 1234567890 | NULL   |

|    2 | rajshree paanmasala | Bhopal  | CE     | 123400000  | NULL   |

|    3 | Ravi                | Bhojpal | CSE    | 123400000  | NULL   |

|    4 | Pankaj              | Sehore  | Ec     | 333333333  | NULL   |

|    5 | Raju                | Bhopal  | CIVIl  | 000000000  | NULL   |

|   10 | Prince              | bhopal  | NULL   | NULL       | NULL   |

|   11 | Ram Vilash Paswan   | bhopal  | NULL   | NULL       | NULL   |

+------+---------------------+---------+--------+------------+--------+

7 rows in set (0.004 sec)



mysql> **update admission set  aadhar = '01125532553' where sid=10;**

Query OK, 1 row affected (0.032 sec)

Rows matched: 1  Changed: 1  Warnings: 0



mysql> **select \* from admission ;**

+------+---------------------+---------+--------+------------+-------------+

| Sid  | name                | city    | branch | mobile     | aadhar      |

+------+---------------------+---------+--------+------------+-------------+

|    1 | Nilesh              | Bhopal  | CSE    | 1234567890 | NULL        |

|    2 | rajshree paanmasala | Bhopal  | CE     | 123400000  | NULL        |

|    3 | Ravi                | Bhojpal | CSE    | 123400000  | NULL        |

|    4 | Pankaj              | Sehore  | Ec     | 333333333  | NULL        |

|    5 | Raju                | Bhopal  | CIVIl  | 000000000  | NULL        |

|   10 | Prince              | bhopal  | NULL   | NULL       | 01125532553 |

|   11 | Ram Vilash Paswan   | bhopal  | NULL   | NULL       | NULL        |

+------+---------------------+---------+--------+------------+-------------+

7 rows in set (0.005 sec)



mysql> **alter table admission drop  city;**

Query OK, 0 rows affected (0.095 sec)

Records: 0  Duplicates: 0  Warnings: 0



mysql> **select \* from admission ;**

+------+---------------------+--------+------------+-------------+

| Sid  | name                | branch | mobile     | aadhar      |

+------+---------------------+--------+------------+-------------+

|    1 | Nilesh              | CSE    | 1234567890 | NULL        |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL        |

|    3 | Ravi                | CSE    | 123400000  | NULL        |

|    4 | Pankaj              | Ec     | 333333333  | NULL        |

|    5 | Raju                | CIVIl  | 000000000  | NULL        |

|   10 | Prince              | NULL   | NULL       | 01125532553 |

|   11 | Ram Vilash Paswan   | NULL   | NULL       | NULL        |

+------+---------------------+--------+------------+-------------+

7 rows in set (0.004 sec)



mysql> **select \* from admission limit 4 ;**

+------+---------------------+--------+------------+--------+

| Sid  | name                | branch | mobile     | aadhar |

+------+---------------------+--------+------------+--------+

|    1 | Nilesh              | CSE    | 1234567890 | NULL   |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL   |

|    3 | Ravi                | CSE    | 123400000  | NULL   |

|    4 | Pankaj              | Ec     | 333333333  | NULL   |

+------+---------------------+--------+------------+--------+

4 rows in set (0.008 sec)



mysql> **select \* from admission  ;**

+------+---------------------+--------+------------+-------------+

| Sid  | name                | branch | mobile     | aadhar      |

+------+---------------------+--------+------------+-------------+

|    1 | Nilesh              | CSE    | 1234567890 | NULL        |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL        |

|    3 | Ravi                | CSE    | 123400000  | NULL        |

|    4 | Pankaj              | Ec     | 333333333  | NULL        |

|    5 | Raju                | CIVIl  | 000000000  | NULL        |

|   10 | Prince              | NULL   | NULL       | 01125532553 |

|   11 | Ram Vilash Paswan   | NULL   | NULL       | NULL        |

+------+---------------------+--------+------------+-------------+

7 rows in set (0.007 sec)



mysql> **select \* from admission limit 0,1 ;**

+------+--------+--------+------------+--------+

| Sid  | name   | branch | mobile     | aadhar |

+------+--------+--------+------------+--------+

|    1 | Nilesh | CSE    | 1234567890 | NULL   |

+------+--------+--------+------------+--------+

1 row in set (0.007 sec)



mysql> **select \* from admission limit 0,2 ;**

+------+---------------------+--------+------------+--------+

| Sid  | name                | branch | mobile     | aadhar |

+------+---------------------+--------+------------+--------+

|    1 | Nilesh              | CSE    | 1234567890 | NULL   |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL   |

+------+---------------------+--------+------------+--------+

2 rows in set (0.005 sec)



mysql> **select \* from admission limit 2,2 ;**

+------+--------+--------+-----------+--------+

| Sid  | name   | branch | mobile    | aadhar |

+------+--------+--------+-----------+--------+

|    3 | Ravi   | CSE    | 123400000 | NULL   |

|    4 | Pankaj | Ec     | 333333333 | NULL   |

+------+--------+--------+-----------+--------+

2 rows in set (0.004 sec)



mysql> **select \* from admission ;**

+------+---------------------+--------+------------+-------------+

| Sid  | name                | branch | mobile     | aadhar      |

+------+---------------------+--------+------------+-------------+

|    1 | Nilesh              | CSE    | 1234567890 | NULL        |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL        |

|    3 | Ravi                | CSE    | 123400000  | NULL        |

|    4 | Pankaj              | Ec     | 333333333  | NULL        |

|    5 | Raju                | CIVIl  | 000000000  | NULL        |

|   10 | Prince              | NULL   | NULL       | 01125532553 |

|   11 | Ram Vilash Paswan   | NULL   | NULL       | NULL        |

+------+---------------------+--------+------------+-------------+

7 rows in set (0.004 sec)



mysql> **select \* from admission limit 3,3 ;**

+------+--------+--------+-----------+-------------+

| Sid  | name   | branch | mobile    | aadhar      |

+------+--------+--------+-----------+-------------+

|    4 | Pankaj | Ec     | 333333333 | NULL        |

|    5 | Raju   | CIVIl  | 000000000 | NULL        |

|   10 | Prince | NULL   | NULL      | 01125532553 |

+------+--------+--------+-----------+-------------+

3 rows in set (0.006 sec)



mysql> **select \* from admission limit 2 offset 3 ;**

+------+--------+--------+-----------+--------+

| Sid  | name   | branch | mobile    | aadhar |

+------+--------+--------+-----------+--------+

|    4 | Pankaj | Ec     | 333333333 | NULL   |

|    5 | Raju   | CIVIl  | 000000000 | NULL   |

+------+--------+--------+-----------+--------+

2 rows in set (0.005 sec)



mysql> **select name from admission limit 2 offset 3 ;**

+--------+

| name   |

+--------+

| Pankaj |

| Raju   |

+--------+

2 rows in set (0.007 sec)



mysql> **select name,branch from admission limit 2 offset 3 ;**

+--------+--------+

| name   | branch |

+--------+--------+

| Pankaj | Ec     |

| Raju   | CIVIl  |

+--------+--------+

2 rows in set (0.005 sec)



mysql> **select branch,name from admission limit 2 offset 3 ;**

+--------+--------+

| branch | name   |

+--------+--------+

| Ec     | Pankaj |

| CIVIl  | Raju   |

+--------+--------+

2 rows in set (0.005 sec)



mysql> **select \* from admission order by  name  ;**

+------+---------------------+--------+------------+-------------+

| Sid  | name                | branch | mobile     | aadhar      |

+------+---------------------+--------+------------+-------------+

|    1 | Nilesh              | CSE    | 1234567890 | NULL        |

|    4 | Pankaj              | Ec     | 333333333  | NULL        |

|   10 | Prince              | NULL   | NULL       | 01125532553 |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL        |

|    5 | Raju                | CIVIl  | 000000000  | NULL        |

|   11 | Ram Vilash Paswan   | NULL   | NULL       | NULL        |

|    3 | Ravi                | CSE    | 123400000  | NULL        |

+------+---------------------+--------+------------+-------------+

7 rows in set (0.009 sec)



mysql> **select \* from admission order by  name desc ;**

+------+---------------------+--------+------------+-------------+

| Sid  | name                | branch | mobile     | aadhar      |

+------+---------------------+--------+------------+-------------+

|    3 | Ravi                | CSE    | 123400000  | NULL        |

|   11 | Ram Vilash Paswan   | NULL   | NULL       | NULL        |

|    5 | Raju                | CIVIl  | 000000000  | NULL        |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL        |

|   10 | Prince              | NULL   | NULL       | 01125532553 |

|    4 | Pankaj              | Ec     | 333333333  | NULL        |

|    1 | Nilesh              | CSE    | 1234567890 | NULL        |

+------+---------------------+--------+------------+-------------+

7 rows in set (0.006 sec)





mysql> **select \* from admission order by  Sid desc ;**

+------+---------------------+--------+------------+-------------+

| Sid  | name                | branch | mobile     | aadhar      |

+------+---------------------+--------+------------+-------------+

|   11 | Ram Vilash Paswan   | NULL   | NULL       | NULL        |

|   10 | Prince              | NULL   | NULL       | 01125532553 |

|    5 | Raju                | CIVIl  | 000000000  | NULL        |

|    4 | Pankaj              | Ec     | 333333333  | NULL        |

|    3 | Ravi                | CSE    | 123400000  | NULL        |

|    2 | rajshree paanmasala | CE     | 123400000  | NULL        |

|    1 | Nilesh              | CSE    | 1234567890 | NULL        |

+------+---------------------+--------+------------+-------------+

7 rows in set (0.005 sec)

