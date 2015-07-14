# PostgreSQL

We used a PostgreSQL database as our database. To install the database, we followed [this guide](https://help.ubuntu.com/community/PostgreSQL) on the Ubuntu Community forums for setting up a user named `postgres` specifically for managing the database. In particular, we followed the [installation](https://help.ubuntu.com/community/PostgreSQL/#Installation) and [basic setup](https://help.ubuntu.com/community/PostgreSQL/#Basic_Server_Setup) instructions.

### Connecting to the Database

To connect to the database, we must run the `psql` command under the `postgres` user (the admin for the database) by running the command:

```
sudo -u postgres psql
```

After entering the password for the current user (which must be a `sudo`er), you will be greeted with:

```
psql (9.3.9)
Type "help" for help.

postgres=#
```

To connect to the database that we are using we type

```
postgres=# \connect leagueofdowning
```

where `leagueofdowning` is the name of our database (Note that you see all databases on your database server by typing `\list` at any time, even after connecting to a database). To make sure that we are connected to the right database, we can check to make sure that all the tables in the database match what we expect by typing:

```
postgres=# \dt
              List of relations
 Schema |       Name       | Type  |  Owner   
--------+------------------+-------+----------
 public | Champion         | table | postgres
 public | ChampionToItem   | table | postgres
 public | Item             | table | postgres
 public | Player           | table | postgres
(4 rows)
```

`\dt` here is short for "describe tables". Now that we know we are in the right database, we are able to edit the tables as necessary, rather than having to edit the tables using SQLAlchemy.

To exit the prompt, either hit `Ctrl-D` on the keyboard (Linux) or just type:

```
postgres=# \q
```

### The Database Relational Model

Our database has four tables: `Champions`, `Items`, `Players`, `ChampionsToItems`, the latter of which creates a many-to-many relationship from `Champions` to `Items` on each champion's recommended items (i.e. a champion has many recommended items, and each item can be recommended for many champions).

We used [SQLAlchemy](http://www.sqlalchemy.org/)'s ORM in order to manage the tables and add items to the tables using our scraped data, as well as for creating initial skeleton of the tables (Some columns and constraints were added at a later time using the `psql` prompt).

### Getting Around SQLAlchemy's Primary Key

SQLAlchemy by default adds an auto-incrementing sequence to a primary key that you place on a particular table. So, the first row you add to a table will have a primary key value of 1, the next row added will have a value of 2, etc. This behavior is not ideal for our purposes since the League of Legends API provides us with `Item`, `Champion`, AND `Player` ID's that are used internally (and shared across the different sources, so using them to connect with each other is convenient). To get around this we created an `id` column on each of the tables to be the primary key, but we don't use the `id` column. Instead, we use a second column (`champion_id`, `item_id`, etc.) that we set to be `UNIQUE` in the database. This allows us to manually set the *actual* ID that we want to use rather than using an auto-incrementing `id`. Setting these values to be `UNIQUE` can either be done directly in the database by executing a command similar to this command in the `psql` prompt:

```
ALTER TABLE "Champion" ADD UNIQUE (champion_id);
```

or by setting an attribute `unique=True` when defining the column in the SQLAlchemy file. Note that you must connect to the database using the process described [above](#Connecting to the Database)

### Using SQLAlchemy to Model the Database Schema
