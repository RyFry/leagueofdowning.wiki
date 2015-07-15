# PostgreSQL

We used a PostgreSQL database as our database. To install the database, we followed [this guide](https://help.ubuntu.com/community/PostgreSQL) on the Ubuntu Community forums for setting up a user named `postgres` specifically for managing the database. In particular, we followed the [installation](https://help.ubuntu.com/community/PostgreSQL/#Installation) and [basic setup](https://help.ubuntu.com/community/PostgreSQL/#Basic_Server_Setup) instructions.

### Connecting to the Database

To connect to the database, we run the `psql` command under the `postgres` user (the admin for the database) by running the command:

```
sudo -u postgres psql
```

After entering the password for the current user (which must be a `sudo`er), we are greeted with:

```
psql (9.3.9)
Type "help" for help.

postgres=#
```

To connect to the database that we are using we type:

```
postgres=# \connect leagueofdowning
```

where `leagueofdowning` is the name of our database (Note that by typing `\list` at any time, even after connecting to a database, will list all databases on the database server). To make sure that we are connected to the right database, we type:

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

We used [SQLAlchemy](http://www.sqlalchemy.org/)'s ORM in order to manage the tables and add items to the tables using our scraped data, as well as for creating an initial skeleton for the tables (Some columns and constraints were added at a later time using the `psql` prompt).

### Getting Around SQLAlchemy's Primary Key

SQLAlchemy by default adds an auto-incrementing sequence to any `Integer` primary key placed on a particular table (SQLAlchemy complains if a primary key is not defined, as it should). So, the first row added to a table will have a primary key value of 1, the next row added will have a value of 2, etc. This behavior is not ideal for our purposes since the League of Legends API provides us with `Item`, `Champion`, AND `Player` ID's that are used internally (and shared across the different sources, so using them to connect with each other is convenient). To get around this we created an `id` column on each of the tables to be the primary key, but we do not use the `id` column. Instead, we use a second column (`champion_id`, `item_id`, etc.) that we set to be `UNIQUE` in the database. This allows us to manually set the *actual* ID that we want to use rather than using an auto-incrementing `id`. Setting these values to be `UNIQUE` can either be done directly in the database by executing a command similar to this command in the `psql` prompt:

```
ALTER TABLE "Champion" ADD UNIQUE (champion_id);
```

or by setting an attribute `unique=True` when defining the column in the SQLAlchemy file. Note that it is necessary to first connect to the database using the process described above.

### Using SQLAlchemy to Model the Database Schema

Let's look at how we model the `Item` table. We do this using a class that extends something in SQLAlchemy called the `declarative_base()`.

```
from sqlalchemy import Column, Integer, String, Float
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class Item (Base) :
   __tablename__ = "Item"

   id = Column(Integer, primary_key=True)
   item_id = Column(Integer, unique=True, nullable=False)
   name = Column(String, nullable=False)
   ...
   def __repr__ (self) :
      return ("...") % (...)
```

Here, the first `...` represents the additional attributes that we have in our database. The `...` in quotes is a string representation of the table that we chose and the third `...` is however many replacements needed in the formatted string (Note that the third `...` is not necessary if string concatenation is used instead of a formatted string).

The important parts here are that the `Item` class must inherit from `Base`, which we have defined as the return value of `declarative_base()`. This lets SQLAlchemy register the class as a table with what is called the `metadata` (an attribute of `Base` that keeps track of the tables). Each class that extends `Base` needs to have defined a `__tablename__`. This tells SQLAlchemy what the table is called in the actual database.

You can see the `id` column that we described above as well as the "ID" that we chose to be a `UNIQUE`, `NOT NULL` column in the table.

### Connecting to the Database Using SQLAlchemy

To connect to the database using SQLAlchemy, we do:

```
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine('postgresql://postgres:pw@localhost/leagueofdowning')
Session = sessionmaker(bind=engine)
session = Session()

<do what we want>

session.close()
```

This connects to the database by creating an engine using the `postgres` user and the `postgres` user's password (which here is replaced with `pw`), then creates a session on the database, allows us to do whatever we want to the database (as long as the user we are connecting as has the appropriate permissions **on the database**), and then closes the session.

The `<do what we want>` can be anything from `insert()`ing rows into tables, `update()`ing rows in the table, or even `delete()`ing rows from a table. We do not do any deletes since our scraped data is static, but it may be necessary to insert more rows at some point.

Fine grain tuning the column properties (i.e. removing/adding columns from/to a table) or constraints on columns (i.e. making a column `UNIQUE` or `NOT NULL`) using SQLAlchemy is not ideal, and as such it best to use the methods described above to directly connect to the database using `psql`.
