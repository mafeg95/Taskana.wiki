## Users table 

|column name   |data type   |details   |
|-----|-----|-----|
|id   |integer   |not null, primary key   |
|username   |string   |not null, indexed   |
|email   |string   |not null, indexed, unique   |
|password_digest   |string   |not null   |
|session_token   |string   |not null, indexed, unique   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |


## Tasks table
 
|column name   |data type   |details   |
|-----|-----|-----|
|id   |integer   |not null, primary key   |
|body   |text   |not null   |
|title   |string   |not null   |
|author_id   |integer   |not null, indexed, unique   |
|assignee_id   |integer   |not null, indexed, unique   |
|due_date   |datetime   |not null, indexed, unique   |
|project_id   |integer   |not null, indexed, unique   |
|column_id   |integer   |not null, indexed, unique   |
|create_at   |datetime   |not null   |
|update_at   |datetime   |not null   |


## Column table
 
|column name   |data type   |details   |
|-----|-----|-----|
|id   |integer   |not null, primary key   |
|name   |string   |not null   |
|project_id   |integer   |not null, indexed, unique   |
|create_at   |datetime   |not null   |
|update_at   |datetime   |not null   |

## Projects table

|column name   |data type   |details   |
|-----|-----|-----|
|id   |integer   |not null, primary key   |
|name   |string    |not null   |
|team_id   |integer   |not null, unique, indexed   |
|layout   |boolean   |not null   | (layout would be either list or column)
|create_at   |datetime   |not null   |
|update_at   |datetime   |not null   |


## Teams table 

|column name   |data type   |details   |
|-----|-----|-----|
|id   |integer   |not null, primary key   |
|name   |string   |not null   |
|create_at   |datetime   |not null   |
|update_at   |datetime   |not null   |


## Team membership table 

|column name   |data type   |details   |
|-----|-----|-----|
|id   |integer   |not null, primary key   |
|members_id   |integer   |not null, indexed, unique   |
|team_id   |integer   |not null, indexed, unique   |
|create_at   |datetime   |not null   |
|update_at   |datetime   |not null   |