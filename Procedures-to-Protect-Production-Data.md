This is a quick summary of techniques to protect production databases from data loss.

Examples are in PostgreSQL since it's popular, concrete, and what I'm currently using. However, most are generally applicable (even to non-SQL databases).

Implement Point-in-Time Recovery (PITR)
---------------------------------------

When (not if) you delete production data, this will greatly aid in recovery.

On PostgreSQL, this requires active Write-Ahead Log (WAL) archiving and standard base backup.

Know ahead of time how you're going to apply lost writes from the abandoned-but-still-living (no new prod connections, only admin connections) database to the new restored-but-missing-some-writes database. Often this involves a diff and manual commands.

Disconnect from prod before using local
---------------------------------------

My production databases aren't directly accessible to the public internet. To access the cluster from my local machine, I use an SSH tunnel through a VPS which is allowlisted to connect to the database cluster VPSs.

I use an explicit SSH tunnel versus a VPN since it's more manual and more obvious I'm running a hopefully-temporary dangerous connection to the production cluster.

With prod disconnected the vast majority of the time, it greatly lessens the odds I can do anything on my machine that can harm prod.

Minimize manual prod interaction
--------------------------------

Experiment first with local, use it to transcribe the commands you plan on running on prod, before you run on prod.

The SQL commands you intend to execute on prod should carry `UPDATE` => `SELECT COUNT(*)` dry-run armor, as detailed below.

Different passwords for prod, staging, and local
------------------------------------------------

If I mistake prod for staging or local, the wrong password will block my confused access attempt.

Read-only connection
--------------------

With PostgreSQL enable [`default_transaction_read_only`](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-DEFAULT-TRANSACTION-READ-ONLY). Use it like so:

```sh
$ PGOPTIONS='-c default_transaction_read_only=on' psql
```

You can also enable `default_transaction_read_only` in your JDBC connection string or equivalent:

```
jdbc:postgresql://localhost:5432/mydatabase?user=root&password=pass&options=-c%20default_transaction_read_only%3Don
```

If you're already in a read-write SQL session, you can interactively downgrade it to read-only by default:

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY;
```

Then you can still perform writes in an-otherwise read-only session via an explicit `BEGIN TRANSACTION READ WRITE`:

```sql
BEGIN TRANSACTION READ WRITE;
-- UPDATE statements here
COMMIT;
```

What's nice about this technique is it *forces* you enter an explicit transaction, necessitating an explicit `COMMIT`, in order to mutate the database.

[Kaarel Moppel](https://kmoppel.github.io) has a [nice blog posting about read-only PostgreSQL](https://kmoppel.github.io/2025-03-27-til-starting-in-read-only-the-easy-way/). See also [Jonathan Katz's](https://jkatz05.com) ["Read-Only" Mode for PostgreSQL](https://jkatz05.com/post/postgres/postgres-read-only/).

Do not connect GUI tools to prod
--------------------------------

Prod isn't an exploratory playground, you only connect when you have a task at hand defined by a set of previously-developed-and-debugged commands to execute. Quoting [documentation from the excellent Postico app](https://eggerapps.at/postico2/documentation/read-only-connections.html):

>A lot of people look for a way to make a connection read-only so they can safely connect to production servers. However, making the connection read-only is not going to make this safe. Even with a read-only connection, you can cause problems when connecting to a production server.

>**We do not recommend connecting to production servers with Postico** (or any other GUI tool). The problem is that GUI tools don't allow you to control which queries are sent, and even read-only queries can have harmful effects.

>For example, Postico by default counts rows in tables. When tables are very large, this can cause performance degradations on the production server.

>Also, long running transactions can prevent or delay certain tasks that need to wait for transactions to finish. Postico generally doesn't leave transactions open, but long running queries or manually started transactions can have this problem.

>When you connect to production servers:

>- Disable the "always count rows" preference in Postico.
>- Avoid long running or expensive queries that could impact application performance.
>- Make sure to close all windows and tabs once you are done to avoid lingering connections.
>- We do not recommend connecting to production servers. If something goes wrong, it's your fault.

An acceptable exception is if you know you're connecting to a read-only replica for the explicit purpose of exploring live data. Then you should ensure your read-only replica has a different password than prod accepting writes. Also, ensure your replica you're supposedly connecting to is indeed read-only replica:

```sql
SELECT pg_is_in_recovery();
```

Since you won't even risk a GUI tool commanding prod, it goes without saying you certainly shouldn't let a probabilistic LLM agent connect to prod.

Connect as Read-Only User
-------------------------

PostgreSQL v14 and later have a built-in `pg_read_all_data` role that applies read-only rights across all schemas and tables.

```sql
CREATE USER readonly_user WITH PASSWORD 'pass';
GRANT CONNECT ON DATABASE mydb TO readonly_user;
GRANT pg_read_all_data TO readonly_user;
```

It's there, but I prefer read-only connections to read-only users since I barely engage the complexity of proper database users since vast majority of my code is web-centric, with a single user: the web app. If you engage proper database users, you'll need to seriously consider adding ` --no-acl` to your `pg_dump` command, for instance (which entails trade-offs).

Disable autocommit
------------------

Disable autocommit by adding this to your `~/.psqlrc`:

```
\set AUTOCOMMIT off
```

This will save you from an errant `return` keystroke severing off your `WHERE` clause `DELETE`ing or `UPDATE`ing all the rows in the table:

```sql
-- Meant to type UPDATE t_customer SET c_last_name = 'Smith' where id = 42;
UPDATE t_customer SET c_last_name = 'Smith'; -- OOPS slipped onto semicolon key, right next to single-quote
#> UPDATE 137106 -- Uh oh, now every customer has the last name of Smith.
```

Always Use Transactions
-----------------------

You get this behavior enforced for free if you use read-only connections, as detailed above. But if you don't, you can obviously just use discipline:

```sql
BEGIN TRANSACTION;
UPDATE t_customer SET c_last_name = 'Smith' -- OOPS again
#> UPDATE 137106
ROLLBACK; -- Undo mistake
```

Write Your `WHERE` Clause First
-------------------------------

Start with a harmless `SELECT COUNT(*)` when drafting your `WHERE` clause.

Instead of directly executing your `UPDATE` like so:

```sql
UPDATE t_customer SET c_order_completed = true WHERE c_email = 'alice@example.com';
#> UPDATE 2 -- OOPS, we unexpectedly have 2 customers with the same email?!
```

Make it two steps. **First**, test your `WHERE` clause in context of an `SELECT COUNT(*)` to ensure your assumptions hold. If it does, **then** re-use that clause in your `UPDATE`:

```sql
-- Happy Path:
SELECT COUNT(*) FROM t_customer WHERE c_email = 'alice@example.com';
#>  count
#> -------
#>      1
-- Re-use the WHERE clause from above:
UPDATE t_customer SET c_order_completed = true WHERE c_email = 'alice@example.com'
=> UPDATE 1

-- Unexpected Sad Path, but can abort due to noticed unexpected condition:
SELECT COUNT(*) FROM t_customer WHERE c_email = 'alice@example.com';
#>  count
#> -------
#>      2
-- OOPS, we unexpectedly have 2 customers with the same email?!
```

Use `RETURNING *` to Double-Check Mutated Data
----------------------------------------------

Don't sleep on `RETURNING *`.

Add it as a suffix to your `UPDATE` and `DELETE` statements to double-check the data matches what you expected that was just overwritten.

For `UPDATE`:

```sql
-- Correct 'Alicee' => 'Alice' customer name typo:
UPDATE t_customer SET c_name = 'Alice' WHERE c_email = 'alice@example.com' RETURNING *;
#>  id | c_name | c_email
#> ----+--------+-------------------
#>  42 | Bob    | alice@example.com
#> (1 row)
#> UPDATE 1
-- OOPS, the customer's previous name was 'Bob'?! Something's wrong.
```

For `DELETE`:

```sql
DELETE t_customer WHERE c_email = 'alice@example.com' RETURNING *;
#>  id | c_name | c_email
#> ----+--------+-------------------
#>  42 | Alice  | alice@example.com
#>  69 | Bob    | alice@example.com
#> (2 rows)
#> DELETE 2
-- OOPS, Bob was sharing Alice's email address?!
```
