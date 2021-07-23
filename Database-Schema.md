## **`user_table`**

|   column name     |   data type |         details       |
|:-----------------:|:-----------:|:---------------------:|
| `id`              | integer     | not null, primary key |
| `username`        | string      | not null              |
| `password_digest` | string      | not null              |
| `session_token`   | bigInt      | not null, indexed     |
| `cart_id`         | integer     |                       |
| `review_id`       | integer     |                       |

* index on **`username`**, unique: true 
* index on **`session_token`**, unique: true 