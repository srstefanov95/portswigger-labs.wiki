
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

