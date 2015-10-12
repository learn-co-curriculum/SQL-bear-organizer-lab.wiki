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

### Selecting all the bears names and ages that are alive in youngest to oldest order

```ruby
def selects_all_bears_names_and_ages_that_are_alive_and_order_youngest_to_oldest 
  "SELECT bears.name, bears.age FROM bears WHERE alive='TRUE' ORDER BY bears.age ASC;"
end
```

### Selecting the oldest bear

```ruby
def selects_oldest_bear_and_returns_name_and_age 
  "SELECT bears.name, bears.age FROM bears ORDER BY bears.age DESC LIMIT 1;"
end
```

### Selecting most prominent color

```ruby
def selects_most_prominent_color_and_returns_with_count
  "SELECT bears.color, COUNT(bears.color) FROM bears GROUP BY bears.color ORDER BY COUNT(*) DESC LIMIT 1;"
end
```

### Selecting the bear that killed Tim

```ruby
def selects_bear_that_killed_Tim 
  "SELECT * FROM bears WHERE bears.name IS NULL;"
end
```