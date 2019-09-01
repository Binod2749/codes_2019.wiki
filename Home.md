                                                    ** -ORACLE **

It is a DBMS, which manages a large amount of data in a multi user environment so that many users concurrently access the data. It also provides security and Recovery. It stores and manages data using relational model.

Oracle is the name of database management system developed by Oracle Corporation.

Oracle server manages data in the database. Users access Oracle server using SQL commands. So Oracle server receives SQL commands from users and executes them on the database.


**Logical Structure**

Logical Structure is independent of Physical structure. Each Oracle database contains the following components.

1. Tablespaces
2. Segments
3. Extents
4. Blocks

**Tablespace **

Each Database is a collection of tablespaces. For example we can use a table space called PAYROLL to store all the data related to payroll application.

Every database contains SYSTEM tablespace. This is automatically created when a database is created. SYSTEM tablespace contains the data dictionary tables.

It is possible to make tablespace temporarily unavailable by making it off-line and makes it available again by changing it to on-line. By making a tablespace off-line, DBA can take the backup.

                                        
**Segments**

Data into table spaces comes in the form of segments. 
Example Table is a segment

An Oracle database requires up to 4 types of segments

1. Data segments ==>It is used to store data of tables
2. Index Segments ==>Used to store indexes
3. Rollback segments ==>Undo information is stored
4. Temporary segments ==>Oracle stores Temporary tables

**Extents**

The storage space is allocated to segments is in the form of Extents. Each Tablespace contains 65536 data files N number of such Table spaces creates a database. An extent is made with in a data file. N Number of continuous db blocks makes up an Extent.

**Blocks**


**oracle database architecture**
https://docs.oracle.com/cd/E25178_01/server.1111/e25789/memory.htm





** Data manipulation language(DML)**
INSERT
UPDATE
DELETE
MERGE







 





