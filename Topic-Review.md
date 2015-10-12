# Topic Review

## Objectives

+ Create tables using sql
+ Insert data to existing tables using sql
+ Use select statements to query tables

## Setup

+ Start with the `create` and `insert` statements already done.

```sql
/* create.sql */

CREATE TABLE bears (
  id INTEGER PRIMARY KEY,
  name TEXT,
  age INTEGER,
  gender CHAR(1),
  color TEXT,
  temperament TEXT,
  alive BOOLEAN
);
```

```sql
/* insert.sql */

INSERT INTO bears VALUES (1,"Mr. Chocolate", 20, "M", "dark brown", "calm", 1);
INSERT INTO bears VALUES (2,"Rowdy", 10, "M", "black", "intense", 1);
INSERT INTO bears VALUES (3,"Tabitha", 6, "F", "dark brown", "Nice", 0);
INSERT INTO bears VALUES (4,"Seargeant Brown", 19, "M", "Green", "Slimy", 1);
INSERT INTO bears VALUES (5,"Melissa", 13, "F", "dark brown", "goofy", 1);
INSERT INTO bears VALUES (6,"Grinch", 2, "M", "Black", "Grinchy", 1);
INSERT INTO bears VALUES (7,"Wendy", 12, "F", "Blue", "naive", 0);
INSERT INTO bears VALUES (8,null, 20, "M", "black", "aggressive", 0);
```

## Intro

+ We already have our `create` file, but let us talk about date types, especially `CHAR(1)` and `BOOLEAN`.
+ The most important about the `create` file is, we need to add `integers` without a quote, `booleans` as `1` and `0` and a non existing data as `null`.


### Selecting all the bears names in alphabetical order

```ruby
def selects_all_bears_names_and_orders_in_alphabetical_order 
  "SELECT bears.name FROM bears ORDER BY bears.name ASC;"
end  
```
Whenever we `ORDER BY` sql does `ASC` by default, but to clarify it for students we should write it out.


### Selecting all the bears names and ages that are alive in youngest to oldest order

```ruby
def selects_all_bears_names_and_ages_that_are_alive_and_order_youngest_to_oldest 
  "SELECT bears.name, bears.age FROM bears WHERE alive='TRUE' ORDER BY bears.age ASC;"
end
```

Here we are searching by a `boolean`. In our database the `TRUE` is represented as a `1`.

### Selecting the oldest bear

```ruby
def selects_oldest_bear_and_returns_name_and_age 
  "SELECT bears.name, bears.age FROM bears ORDER BY bears.age DESC LIMIT 1;"
end
```

`LIMIT 1` just returns one record/row from our database. This is a very powerful sql statement, by using this statement we will make our interaction time with our database faster. If we did pure Ruby and we had a table with millions of records, sql would return every each of them and then we would say something like `.first` but this sql statement will return us just that one row.


### Selecting the bear that killed Tim

```ruby
def selects_bear_that_killed_Tim 
  "SELECT * FROM bears WHERE bears.name IS NULL;"
end
```

In sql, if the value of a cell is empty, we can use the `IS NULL` to query for that cell.