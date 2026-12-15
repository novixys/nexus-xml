# What is `xpathsql`

Xpathsql is a tool which converts XPath queries to SQL and runs the query on the database created by `nexus-xml`. When `nexus-xml` processes one or more XML files, it creates an Sqlite database along with the automatic mapping of XML elements and attributes to SQL tables and columns. `xpathsql` uses this database to process XPath queries, convert the query to SQL and runs the query against the database.

Xpathsql supports a limited set of XPath directives. We explain the supported directives with examples below.

# How can I create an Sqlite database from XML?

The following command shows how to run `nexus-xml` to create an Sqlite database by processing one or more XML files. It uses a streaming architecture so it can process multi-GB files without running into out-of-memory errors. It can also merge data from multiple XML files so your queries effectively run on data merged from multiple XML files.

```shell
./nexus-xml -f users-10000.db /path/to/xml/users-10000.xml
```

- The command above assumes that `nexus-xml` is located in the current directory. Adjust the path if this is not the case.
- The Sqlite database created above is named `users-10000.db` in the current directory using the `-f` option.
- The path to the XML file is specified last.

Once the command completes, you will have an Sqlite database called `users-10000.db` in the current directory. Let us now see how to run XPath queries on this database.

## Running XPath queries

`xpathsql` supports a subset of the complete XPath specification. It includes support for the most important XPath directives that we deemed useful for this scenario.

Also unlike other XPath tools, `xpathsql` prints results in a tabular format rather than XML. This is because we felt that data in a tabular format is easier to understand when processing large amounts of data.

You can use `xpathsql` to automatically determine the SQL required to run the query. Most importantly, you may find it invaluable for showing the join conditions for properly extracting data from SQL tables matching a given XPath. This is one of the primary uses of `xpathsql`. You can get the SQL query and the join conditions and run the query directly on the Sqlite database using a tool of your choice - such as the `sqlite3` program or use `python` to run these queries on the database.

It also supports a `-n` option to just print the complete query matching the XPath without actually executing the query. This is useful for getting the query and join conditions without drowning in the output rows extracted from the tool.

With that introduction, let us get on with checking out the capabilities of `xpathsql`.

## Selection of elements

We will use the following example XML to explain stuff below. The following example shows two `<user>` elements under the root `<users>` element.

```xml
<users generated="2026-12-14T05:36:54.000Z" count="100">
  <user id="1">
    <firstName>Liam</firstName>
    <lastName>Johnson</lastName>
    <email>liam.johnson@yahoo.com</email>
    <age>19</age>
    <registered>2016-02-02</registered>
    <active>true</active>
  </user>
  <user id="2">
    <firstName>Olivia</firstName>
    <lastName>Williams</lastName>
    <email>olivia.williams@outlook.com</email>
    <age>20</age>
    <registered>2017-03-03</registered>
    <active>true</active>
  </user>
</users>
```

### Selecting a column: `users` -> `user` -> `email`

The following command selects the column `email` in the table `user`. Also the `-v` options shows the generated SQL so you run this query yourself in an external tool or program.

```shell
./xpathsql -v users-10000.db '/users/user/email'
```

And the output (remember, `xpathsql` prints output in tabular form)

```text
XPath: /users/user/email
Generated SQL:
SELECT [user].email FROM [users]
  INNER JOIN [user] ON [user].[users__id] = [users].__id
ORDER BY [user].__id ASC;
==================================
| email                          |
==================================
| liam.johnson@yahoo.com         |
| olivia.williams@outlook.com    |
...

```

### Selecting all columns in the table `user`

In the example above `email` is a column in the table `user` which is in turn a child of the `users` table. To view the complete `user` table, use the command shown below.


```shell
./xpathsql -v users-10000.db '/users/user'
```

Output:

```
XPath: /users/user
Generated SQL:
SELECT [user].* FROM [users]
  INNER JOIN [user] ON [user].[users__id] = [users].__id
ORDER BY [user].__id ASC;
====================================================================================================================
| __id  | users__id | firstName | lastName  | email                          | age | registered | active | user@id |
====================================================================================================================
| 1     | 1         | Liam      | Johnson   | liam.johnson@yahoo.com         | 19  | 2016-02-02 | true   | 1       |
| 2     | 1         | Olivia    | Williams  | olivia.williams@outlook.com    | 20  | 2017-03-03 | true   | 2       |
| 3     | 1         | Noah      | Brown     | noah.brown@company.io          | 21  | 2018-04-04 | true   | 3       |
| 4     | 1         | Ava       | Jones     | ava.jones@work.org             | 22  | 2019-05-05 | true   | 4       |
| 5     | 1         | William   | Garcia    | william.garcia@gmail.com       | 23  | 2020-06-06 | true   | 5       |
| 6     | 1         | Sophia    | Miller    | sophia.miller@yahoo.com        | 24  | 2021-07-07 | true   | 6       |
| 7     | 1         | James     | Davis     | james.davis@outlook.com        | 25  | 2022-08-08 | true   | 7       |
<more rows ...>
```

### Applying a `WHERE` condition

Here is how you can apply an SQL `WHERE` clause to the query using XPath syntax.

```shell
./xpathsql -v users-10000.db '/users/user[lastName = "Brown"]'
```

And the output, along with the generated SQL:

```
XPath: /users/user[lastName = "Thompson"]
Generated SQL:
SELECT [user].* FROM [users]
  INNER JOIN [user] ON [user].[users__id] = [users].__id
WHERE ([user].lastName = ?)
ORDER BY [user].__id ASC;
==============================================================================================================
| __id | users__id | firstName | lastName | email                      | age | registered | active | user@id |
==============================================================================================================
| 22   | 1         | Emily     | Thompson | emily.thompson@outlook.com | 40  | 2017-11-23 | true   | 22      |
| 52   | 1         | Emily     | Thompson | emily.thompson@outlook.com | 20  | 2017-05-25 | true   | 52      |
| 82   | 1         | Emily     | Thompson | emily.thompson@outlook.com | 50  | 2017-11-27 | true   | 82      |
| 112  | 1         | Emily     | Thompson | emily.thompson@outlook.com | 30  | 2017-05-01 | true   | 112     |
| 142  | 1         | Emily     | Thompson | emily.thompson@outlook.com | 60  | 2017-11-03 | true   | 142     |
<more rows ...>
```

### Multiple `WHERE` clauses in the query

Applying multiple conditions to filter the results is just as easy.

```shell
./xpathsql -v users-10000.db '/users/user[lastName = "Thompson"][age = 40]'
```

And here are the results. Note the `WHERE` clause includes multiple conditions joined with an `AND`.

```
XPath: /users/user[lastName = "Thompson"][age = 40]
Generated SQL:
SELECT [user].* FROM [users]
  INNER JOIN [user] ON [user].[users__id] = [users].__id
WHERE ([user].lastName = ?) AND (CAST([user].age AS REAL) = ?)
ORDER BY [user].__id ASC;
==============================================================================================================
| __id | users__id | firstName | lastName | email                      | age | registered | active | user@id |
==============================================================================================================
| 22   | 1         | Emily     | Thompson | emily.thompson@outlook.com | 40  | 2017-11-23 | true   | 22      |
| 172  | 1         | Emily     | Thompson | emily.thompson@outlook.com | 40  | 2017-05-05 | true   | 172     |
| 322  | 1         | Emily     | Thompson | emily.thompson@outlook.com | 40  | 2017-11-15 | true   | 322     |
| 472  | 1         | Emily     | Thompson | emily.thompson@outlook.com | 40  | 2017-05-25 | true   | 472     |
| 622  | 1         | Emily     | Thompson | emily.thompson@outlook.com | 40  | 2017-11-07 | true   | 622     |
<more rows ...>
```

### Selecting records using a subquery

To illustrate how to select records using a subquery, let us get a more complex XML file. The following shows a small snippet of a more complex XML file with many levels of nesting. This file is slightly large too - about 337MB. It is a part of the TCP dataset (Transaction Processing Council dataset - more on this dataset later).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<tpch_customers scale_factor="0.1">
<customer id="1" segment="BUILDING">
  <name>Customer#000000001</name>
  <address>IVhzIApeRb ot,c,E</address>
  <nation>MOROCCO</nation>
  <region>AFRICA</region>
  <phone>25-989-741-2988</phone>
  <acctbal>711.56</acctbal>
  <orders>
    <order id="36422" status="O">
      <order_date>1997-03-04</order_date>
      <total_price>268835.44</total_price>
      <priority>3-MEDIUM</priority>
      <clerk>Clerk#000000532</clerk>
      <lineitems>
        <lineitem number="1" return_flag="N" status="O">
          <quantity>27.00</quantity>
          <extended_price>35840.07</extended_price>
          <discount>0.01</discount>
          <tax>0.07</tax>
          <ship_date>1997-05-02</ship_date>
...
```

Now from this XML suppose we want to select `customer` records where the `order`.`total_price` is less than 900. The query condition is deeper down in the hierarchy while we are selecting nodes from the hierarchy a few levels up. We need the `customer` records where `customer`.`orders`.`order`.`total_price` is less than 900. Here is how to do it.

Note that the database is now called `tpc0.1.db`.

```shell
./xpathsql -v tpc0.1.db '/tpch_customers/customer[orders/order/total_price < 900]'
```

And here is the SQL generated from this XPath. Doing this SQL manually does take some SQL skills.

```sql
SELECT [customer].* FROM [tpch_customers]
  INNER JOIN [customer] ON [customer].[tpch_customers__id] = [tpch_customers].__id
WHERE (EXISTS (SELECT 1 FROM [orders] INNER JOIN [order] ON [order].orders__id = [orders].__id WHERE [orders].customer__id = [customer].__id AND CAST([order].total_price AS REAL) < ?))
ORDER BY [customer].__id ASC;
```

And the output.

```
====================================================================================================================================================================================
| __id  | tpch_customers__id | name               | address                                 | nation    | region      | phone           | acctbal | customer@id | customer@segment |
====================================================================================================================================================================================
| 1553  | 1                  | Customer#000001553 | zS2t71h5ssFkRFiB4EvNtWPqjexC1FaO1MeNutf | ARGENTINA | AMERICA     | 11-879-323-7032 | 5853.10 | 1553        | AUTOMOBILE       |
| 5069  | 1                  | Customer#000005069 | cpsqzGzpmQ4o hd5nCC0JsphzOQ1NIqWj1ICZ   | INDIA     | ASIA        | 18-567-366-8563 | 322.88  | 5069        | BUILDING         |
| 6469  | 1                  | Customer#000006469 | kDCpN,X8RAKe6EHXL6zsygq57               | GERMANY   | EUROPE      | 17-884-283-2518 | 4429.67 | 6469        | MACHINERY        |
| 7103  | 1                  | Customer#000007103 | 6dreOt8bahAnnM690KKdpkcwNgiX2 7GpA0SQ3U | IRAN      | MIDDLE EAST | 20-103-511-5275 | -52.51  | 7103        | MACHINERY        |
| 13933 | 1                  | Customer#000013933 | bzENOn1hYUlKU08EYSV 8vp                 | ETHIOPIA  | AFRICA      | 15-490-173-9907 | 8601.56 | 13933       | BUILDING         |
+-------+--------------------+--------------------+-----------------------------------------+-----------+-------------+-----------------+---------+-------------+------------------+

```

### Support for descendant axes

When the XML hierarchy has many levels and we don't want to specify all the intermediate levels to select records, we can use the XPath dependent axis to select the table or column.

In the following example, suppose we need to sell all records in the `part` table which is several levels deep?

```shell
./xpathsql -v tpc0.1.db '//part'
```

All the join conditions are correctly applied to get to the target level as shown in the SQL generated below. Imagine working out these conditions by hand!

```sql
SELECT [part].* FROM [nexus_documents]
  INNER JOIN [tpch_customers] ON [tpch_customers].[nexus_documents__id] = [nexus_documents].__id
  INNER JOIN [customer] ON [customer].[tpch_customers__id] = [tpch_customers].__id
  INNER JOIN [orders] ON [orders].[customer__id] = [customer].__id
  INNER JOIN [order] ON [order].[orders__id] = [orders].__id
  INNER JOIN [lineitems] ON [lineitems].[order__id] = [order].__id
  INNER JOIN [lineitem] ON [lineitem].[lineitems__id] = [lineitems].__id
  INNER JOIN [part] ON [part].[lineitem__id] = [lineitem].__id
ORDER BY [part].__id ASC;
```

And the output:

```
==================================================================================================================================
| __id  | lineitem__id | name                                            | brand    | type                      | size | part@id |
==================================================================================================================================
| 1     | 1            | olive brown honeydew seashell burlywood         | Brand#25 | MEDIUM BURNISHED STEEL    | 36   | 15412   |
| 2     | 2            | brown peru pale white yellow                    | Brand#12 | LARGE ANODIZED BRASS      | 34   | 14656   |
| 3     | 3            | brown spring puff navajo khaki                  | Brand#24 | MEDIUM ANODIZED TIN       | 1    | 14577   |
| 4     | 4            | hot cyan linen violet sienna                    | Brand#54 | MEDIUM BRUSHED NICKEL     | 33   | 9069    |
| 5     | 5            | rose powder peach metallic deep                 | Brand#35 | PROMO BURNISHED STEEL     | 3    | 18395   |
<more rows ...>
```

## Using boolean operators for filtering

`xpathsql` also supports boolean operators `AND`, `OR` and parenthesized groups `(...)` inside XPath predicates. See the following example. The following query selects records where `total_price` is less than `1000` and `priority` is `2-HIGH`.

```shell
./xpathsql tpc0.1.db '/customer/orders/order[priority = "2-HIGH" and total_price < 1000]'
```

The generated SQL is shown below.

```sql
SELECT [order].* FROM [customer]
  INNER JOIN [orders] ON [orders].[customer__id] = [customer].__id
  INNER JOIN [order] ON [order].[orders__id] = [orders].__id
WHERE ([order].priority = ? AND CAST([order].total_price AS REAL) < ?)
ORDER BY [order].__id ASC;
```

Which outputs the following results:

```
=========================================================================================================
| __id   | orders__id | order_date | total_price | priority | clerk           | order@id | order@status |
=========================================================================================================
| 50829  | 3380       | 1994-09-22 | 872.32      | 2-HIGH   | Clerk#000000169 | 568096   | F            |
| 94995  | 6330       | 1995-03-18 | 979.86      | 2-HIGH   | Clerk#000000628 | 271746   | O            |
| 100020 | 6665       | 1994-07-11 | 915.75      | 2-HIGH   | Clerk#000000941 | 42562    | F            |
| 125683 | 8367       | 1993-11-17 | 900.16      | 2-HIGH   | Clerk#000000532 | 225121   | F            |
| 129675 | 8639       | 1996-03-15 | 995.21      | 2-HIGH   | Clerk#000000817 | 160710   | O            |
+--------+------------+------------+-------------+----------+-----------------+----------+--------------+
```

## Using XPath string functions

XPath has a few string functions which map directly to SQL functions. Some of these are listed below with examples.

### `starts-with()`

When you want perform a prefix substring search on a column, you can use the `starts-with()` XPath function. In the following example, we look for records where the `priority` starts with `2`.

```shell
./xpathsql tpc0.1.db '/customer/orders/order[starts-with(priority, "2")]'
```

This results in the following SQL. As you can see, the SQL `SUBSTR()` function is used for string matching.

```sql
SELECT [order].* FROM [customer]
  INNER JOIN [orders] ON [orders].[customer__id] = [customer].__id
  INNER JOIN [order] ON [order].[orders__id] = [orders].__id
WHERE ((SUBSTR([order].priority, 1, LENGTH(?)) = ?))
ORDER BY [order].__id ASC;
```

And the results:

```
========================================================================================================
| __id  | orders__id | order_date | total_price | priority | clerk           | order@id | order@status |
========================================================================================================
| 6     | 1          | 1995-11-01 | 235155.22   | 2-HIGH   | Clerk#000000465 | 385825   | O            |
| 13    | 2          | 1996-04-10 | 51599.57    | 2-HIGH   | Clerk#000000604 | 100064   | O            |
| 17    | 2          | 1997-05-17 | 222236.47   | 2-HIGH   | Clerk#000000794 | 306439   | O            |
| 22    | 3          | 1993-08-13 | 80130.69    | 2-HIGH   | Clerk#000000092 | 43879    | F            |
| 23    | 3          | 1995-10-29 | 162955.31   | 2-HIGH   | Clerk#000000802 | 53283    | O            |
<more rows ...>
```

### `ends-with()`

Use the `ends-with()` function when you need to find records where the text value ends in the specified string value.

```shell
./xpathsql tpc0.1.db '/customer/orders/order//lineitem[ends-with(ship_mode, "AIR")]'
```

We are trying to find records where the column `lineitem`.`ship_mode` ends in `AIR`. As you can see in the results below, it finds records with `ship_mode` values `AIR` as well as `REG AIR`.

The SQL generated use the function `SUBSTR()` for finding a substring within a column.

The output is as below.

```
===========================================================================================================================================================
| __id  | lineitems__id | quantity | extended_price | discount | tax  | ship_date  | ship_mode | lineitem@number | lineitem@return_flag | lineitem@status |
===========================================================================================================================================================
| 5     | 1             | 31.00    | 40715.09       | 0.09     | 0.04 | 1997-03-29 | REG AIR   | 5               | N                    | O               |
| 6     | 1             | 9.00     | 14424.30       | 0.06     | 0.05 | 1997-06-10 | REG AIR   | 6               | N                    | O               |
| 7     | 1             | 27.00    | 46488.87       | 0.06     | 0.04 | 1997-06-18 | AIR       | 7               | N                    | O               |
| 8     | 2             | 37.00    | 66854.93       | 0.03     | 0.05 | 1993-07-07 | AIR       | 1               | A                    | F               |
| 12    | 2             | 34.00    | 43566.24       | 0.01     | 0.05 | 1993-10-12 | AIR       | 5               | A                    | F               |
<more rows ...>
```

### `contains()`

When you want to perform a substring search, you can use the XPath function `contains()`. In the following example, let us pull up all records when `part`.`type` contains `STEEL` anywhere.

```shell
./xpathsql tpc0.1.db '/customer/orders/order//lineitem/part[contains(type, "STEEL")]'
```

The SQL generated for this expression is shown below. This uses the SQL function `INSTR()` which returns the position of the string in the column text value, 0 if not found.

```sql
SELECT [part].* FROM [customer]
  INNER JOIN [orders] ON [orders].[customer__id] = [customer].__id
  INNER JOIN [order] ON [order].[orders__id] = [orders].__id
  INNER JOIN [lineitems] ON [lineitems].[order__id] = [order].__id
  INNER JOIN [lineitem] ON [lineitem].[lineitems__id] = [lineitems].__id
  INNER JOIN [part] ON [part].[lineitem__id] = [lineitem].__id
WHERE ((INSTR([part].type, ?) > 0))
ORDER BY [part].__id ASC;
```

The resulting output.

```
=================================================================================================================================
| __id  | lineitem__id | name                                            | brand    | type                     | size | part@id |
=================================================================================================================================
| 1     | 1            | olive brown honeydew seashell burlywood         | Brand#25 | MEDIUM BURNISHED STEEL   | 36   | 15412   |
| 5     | 5            | rose powder peach metallic deep                 | Brand#35 | PROMO BURNISHED STEEL    | 3    | 18395   |
| 15    | 15           | gainsboro mint slate blue coral                 | Brand#23 | LARGE POLISHED STEEL     | 43   | 6740    |
| 19    | 19           | cream chartreuse peru peach magenta             | Brand#42 | SMALL BRUSHED STEEL      | 44   | 12072   |
| 20    | 20           | almond burnished orange chocolate moccasin      | Brand#14 | STANDARD POLISHED STEEL  | 50   | 5592    |
<more rows ...>
```
