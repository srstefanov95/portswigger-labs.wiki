
SQL injection (SQLi) is a web security vulnerability that allows an attacker to interfere with the queries that an application makes to its database. This can allow an attacker to view data that they are not normally able to retrieve. This might include data that belongs to other users, or any other data that the application can access. In many cases, an attacker can modify or delete this data, causing persistent changes to the application's content or behavior.

# Lab 1 - SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
Portswigger has provided us a simple shopping application unprotected form SQL injections that displays products in different categories. When the user clicks on the Gifts category for example, their browser requests the URL:

`https://insecure-website.com/products?category=Gifts`

This results in the application making a SQL query to retrieve details of the relevant products in the provided **Gifts** category from the database:

`SELECT * FROM products WHERE category = 'Gifts' AND released = 1`

We can see that the query provides with only 3 products from the **Gifts** category as expected:

<img width="829" height="703" alt="image" src="https://github.com/user-attachments/assets/73718247-2a67-45d3-9fb2-ddd7a671f75e" />

The `released=1` in the SQL query would show us all released and available to purchase products, so we can assume that for unreleased products we should query `released=0`. The application doesn't implement any defenses against SQL injection attacks. This means an attacker can construct the following attack, for example:

`https://insecure-website.com/products?category=Gifts'--`

This results in the following SQL query:

`SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1`

Note that `--` is a comment indicator in SQL. This means that the rest of the query is interpreted as a comment, effectively removing it. In this example, this means the query no longer includes `AND released = 1`. As a result, all products are displayed, including those that are not yet released:

<img width="1714" height="962" alt="image" src="https://github.com/user-attachments/assets/d1e87448-3baf-4ef2-977d-0a2f67e551b0" />

We can now see 4 total products with one unreleased product from the Gifts category as a result of the modified query.

We can use a similar attack to cause the application to display all the products in any category, including categories that they don't know about:

`https://insecure-website.com/products?category=Gifts'+OR+1=1--`

This results in the following SQL query:

SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1

The modified query returns all items where either the category is Gifts, or 1 is equal to 1. As 1=1 is always true, the query will always return all items:

<img width="416" height="848" alt="image" src="https://github.com/user-attachments/assets/b4376833-7254-425e-a33c-b0af67d71eb8" />

# Lab 2 - SQL injection vulnerability allowing login bypass

Imagine an application that lets users log in with a username and password. If a user submits the username `joe` and the password `password123`, the application checks the credentials by performing the following SQL query:

`SELECT * FROM users WHERE username = 'joe' AND password = 'password123'`

If the query returns the details of a user, then the login is successful. Otherwise, it is rejected.

In this case, an attacker can log in as any user without the need for a password, bypassing this insecure authentication. They can do this using the SQL comment sequence -- to remove the password check from the WHERE clause of the query. For example, submitting the username administrator'-- and a blank password results in the following query:

`SELECT * FROM users WHERE username = 'administrator'--' AND password = ''`

This query returns the user whose username is administrator and successfully logs the attacker in as that user because we omit the password check part of the query by effectively commenting it with the dashes --.

Let's review this example from PortSwigger lab. We are at the login page of our simple application. It has a login form vulnerable to SQL injections where we will bypass the authentication by inputting `administrator'--` for username. Here the dashes will omit the password check from the query and we can login without actually knowing the password. In the password input field we can type whatever we like so as not to trigger any validations for required field.

<img width="1492" height="730" alt="image" src="https://github.com/user-attachments/assets/9b8cd514-c4c0-497f-be32-8da8d6e13337" />

And as we can see we have succesfully logged in as the administrator user:

<img width="1471" height="717" alt="image" src="https://github.com/user-attachments/assets/b6c2faa0-fa7e-478a-91b1-30b521d7b235" />

# Lab 3 - SQL injection UNION and ORDER BY attack, determining the number of columns returned by the query

When an application is vulnerable to SQL injection, and the results of the query are returned within the application's responses, we can use the UNION keyword to retrieve data from other tables within the database. This is commonly known as a SQL injection UNION attack.

The UNION keyword enables you to execute one or more additional SELECT queries and append the results to the original query. For example:

`SELECT a, b FROM table1 UNION SELECT c, d FROM table2`

This SQL query returns a single result set with two columns, containing mixed values from columns a and b in table1 and columns c and d in table2.

For a UNION query to work, two key requirements must be met:

- The individual queries must return the same number of columns.
- The data types in each column must be the same between the individual queries. For example in the UNION query above column a from table1 and column c from table 2 must be both type VARCHAR, or column b from table1 and column d from table2 must be both INT.

To carry out a SQL injection UNION attack, make sure that your attack meets these two requirements. This normally involves finding out:

How many columns are being returned from the original query.
Which columns returned from the original query are of a suitable data type to hold the results from the injected query.

Determining the number of columns required
When you perform a SQL injection UNION attack, there are two effective methods to determine how many columns are being returned from the original query.

### ORDER BY injection attack

One method involves injecting a series of ORDER BY clauses and incrementing the specified column index until an error occurs. For example, if the injection point is a quoted string within the WHERE clause of the original query, you would submit:

`' ORDER BY 1--
' ORDER BY 2--
' ORDER BY 3--
etc.`

This series of payloads modifies the original query to order the results by different columns in the result set. The column in an ORDER BY clause can be specified by its index, so you don't need to know the names of any columns. When the specified column index exceeds the number of actual columns in the result set, the database returns an error, such as:

`The ORDER BY position number 3 is out of range of the number of items in the select list.`

This error indicates that the table does not have 3 meaning, meaning that it actually has 2 columns.

Lets examine this Portswigger lab - we again have our simple shopping site and we are on the Accessories category with some items listed.

<img width="1574" height="924" alt="image" src="https://github.com/user-attachments/assets/100aefc7-9b3a-400a-9b02-00514fe0069d" />

From here we will perform an SQL injection, exploiting the ORDER BY index attack in the category parameter to find out how many columns the table contains. 

<img width="1552" height="771" alt="image" src="https://github.com/user-attachments/assets/d0f5399c-08a9-471a-8e60-f16c3e269108" />

When we query with `' ORDER BY 3--` we still see the page with no listings, but no error displayed.

<img width="1616" height="406" alt="image" src="https://github.com/user-attachments/assets/ff3eab7d-a6c0-4571-8284-b7f7b92acdda" />

When we query with `' ORDER BY 4--` however we get a generic error, indicating that the table does not contain 4 columns but only 3.

### UNION injection attack

The other method involves submitting a series of UNION SELECT payloads specifying a different number of null values:

`' UNION SELECT NULL--
' UNION SELECT NULL,NULL--
' UNION SELECT NULL,NULL,NULL--
etc.`

If the number of nulls does not match the number of columns, the database returns an error, such as:

`All queries combined using a UNION, INTERSECT or EXCEPT operator must have an equal number of expressions in their target lists.`

We use NULL as the values returned from the injected SELECT query because the data types in each column must be compatible between the original and the injected queries. NULL is convertible to every common data type, so it maximizes the chance that the payload will succeed when the column count is correct.

As with the ORDER BY technique, the application might actually return the database error in its HTTP response, but may return a generic error or simply return no results. When the number of nulls matches the number of columns, the database returns an additional row in the result set, containing null values in each column.

Using this exploit in the same Portswigger lab:

<img width="1583" height="839" alt="image" src="https://github.com/user-attachments/assets/b8915f1d-ffc4-46a7-be90-93a391b7daa1" />

By injecting `' UNION SELECT NULL, NULL, NULL--` we still see the page and get some result back, meaning that the table does contain at least 3 or more columns.

<img width="1565" height="481" alt="image" src="https://github.com/user-attachments/assets/4d0bedc5-f7b9-4d0a-afa5-4825e69325e4" />

However by adding one more NULL to the query `' UNION SELECT NULL, NULL, NULL, NULL--` we get an error, indicating that the table does not have 4 columns and has exactly 3 columns.

# Lab 4 - SQL injection UNION attack, finding a column containing text

A SQL injection UNION attack enables you to retrieve the results from an injected query. The interesting data that you want to retrieve is normally in string form. This means you need to find one or more columns in the original query results whose data type is, or is compatible with, string data.

After you determine the number of required columns, you can probe each column to test whether it can hold string data. You can submit a series of UNION SELECT payloads that place a string value into each column in turn. For example, if the query returns four columns, you would submit:

' UNION SELECT 'a',NULL,NULL,NULL--
' UNION SELECT NULL,'a',NULL,NULL--
' UNION SELECT NULL,NULL,'a',NULL--
' UNION SELECT NULL,NULL,NULL,'a'--
If the column data type is not compatible with string data, the injected query will cause a database error, such as:

Conversion failed when converting the varchar value 'a' to data type int.
If an error does not occur, and the application's response contains some additional content including the injected string value, then the relevant column is suitable for retrieving string data.

We can expand on the previous attack and not only determine the number of columns, but to also check for the data type of a given column. First we need to find out the exact number of columns by leveraging the attack from lab 3:

<img width="1680" height="812" alt="image" src="https://github.com/user-attachments/assets/0307c911-4471-4be6-971a-8ef3781919b1" />

After a few trials and errors we can determine that the table has 3 columns in total because it returns a page without and error. Afterwards we would determine which column has a text data type by modifying our UNION query attack.

<img width="1511" height="831" alt="image" src="https://github.com/user-attachments/assets/24fcb4c9-5308-4c60-bde2-d863518278fb" />

After some testing we determine that the second column is of type text because it does not return a general error page. Note that the **3UbBqm** string with which I test has been given to me randomly by the lab to verify that I succesfully executed the attack.













