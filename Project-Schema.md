# Database Schema
---
## **`users`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| username      | string        | not null, indexed, unique  |
| email         | string        | not null, indexed, unique  |
| session_token | string        | not null, indexed, unique  |
| password_digest | string      | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`username, unique: true`**
* index on **`email, unique: true`**
* index on **`session_token, unique: true`**

***

## **`goals`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| title         | string        | not null                   |
| user_id       | integer       | not null, indexed          |
| description   | string        | not null                   |
| solved        | boolean       | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`goal_id`**
* **`user_id`** references **`users`**

***

## **`comments`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| goal_id       | integer       | not null, indexed          |
| user_id       | integer       | not null, indexed          |
| description   | string        | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`goal_id`**
* index on **`user_id`**
* **`goal_id`** references **`goal`**
* **`user_id`** references **`users`**

