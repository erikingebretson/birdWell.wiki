## **`users`**

|   column name     |   data type |         details       |
|:-----------------:|:-----------:|:---------------------:|
| `id`              | integer     | not null, primary key |
| `username`        | string      | not null              |
| `password_digest` | string      | not null              |
| `session_token`   | bigInt      | not null, indexed     |
| `cart_id`         | integer     | foreign key           |
| `review_id`       | integer     | foreign key           |

* index on **`username`**, unique: true 
* index on **`session_token`**, unique: true 
* index on **`cart_id`**, unique: true 
* **`cart_id`** index referencing **`carts`** table primary key
* index on **`review_id`**, unique: true 
***

## **`carts`**

|  column name | data type | details               |
|:------------:|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `product_id` | integer   | not null, foreign key |

* index on **`user_id`**, unique: true 
* index on **`product_id`**, unique: true 
***

## **`products`**

|   column name  | data type |        details        |
|:--------------:|:---------:|:---------------------:|
| `id`           | integer   | not null, primary key |
| `product_name` | string    | not null              |
| `size`         | integer   | not null              |
| `colorway`     | string    | not null              |
| `price`        | integer   | not null              |
| `cart_id`      | integer   | foreign key, indexed  |
| `review_id`    | integer   | foreign key, indexed  |

* index on **`cart_id`**, unique: true 
* index on **`review_id`**, unique: true 
***

## **`reviews`**

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `body`        | text      | not null              |
| `stars`       | integer   | not null              |
| `reviewer_id` | integer   | foreign key, indexed  |
| `product_id`  | integer   | foreign key, indexed  |

* index on **`stars`**, unique: true 
* index on **`reviewer_id`**, unique: true 
* index on **`product_id`**, unique: true 
***
