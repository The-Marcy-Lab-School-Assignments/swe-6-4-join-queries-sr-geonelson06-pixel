# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

The difference between INNER JOIN and LEFT JOIN is how they handle unmatched rows between tables. An INNER JOIN only returns rows where there is a match in both tables, meaning any unmatched rows are excluded. In contrast, a LEFT JOIN returns all rows from the left table, even if there is no match in the right table, filling in missing values with NULL. For example, you would use an INNER JOIN to get only users who have bookmarks, since it filters out users without any. You would use a LEFT JOIN if you want to see all users, including those who haven’t created any bookmarks yet.

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

This query returns each user’s username along with the total number of bookmarks they have. It uses a LEFT JOIN to connect the users table with the bookmarks table, which ensures that every user appears in the result even if they don’t have any bookmarks. The COUNT(bookmarks.bookmark_id) counts how many bookmarks are associated with each user. Users with zero bookmarks still appear because LEFT JOIN keeps all rows from the users table and fills in NULL for missing bookmark data. When counting, COUNT ignores NULL values, so those users end up with a count of 0.

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

The pg library is a Node.js package that allows JavaScript applications to connect to and interact with a PostgreSQL database. You can’t write SQL directly in a .js file and expect it to run because JavaScript doesn’t understand SQL or know how to communicate with a database on its own. The pg library acts as a bridge that sends SQL queries from your JavaScript code to the database and returns the results. A connection pool is a group of reusable database connections that your app can use instead of creating a new connection every time. This improves performance and efficiency, especially in applications with many database requests.

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

A parameterized query is a query that uses placeholders for values instead of directly inserting user input into the SQL string. It solves the problem of SQL injection, where malicious users could manipulate input to run harmful SQL commands. By separating the query structure from the data, parameterized queries ensure inputs are treated safely as values rather than executable code.

Using pg, the safe version of the query would look like this:

```js
pool.query('SELECT * FROM users WHERE username = $1', [username]);
```

This version prevents SQL injection because the username is passed as a parameter rather than being directly embedded in the query string.