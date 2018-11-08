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
* id
* body
* title
* author_id (index)
* assignee_id (person who gets assigned the task) (index)
* due_date
* project_id (index)

## Projects table 
* id 
* name
* layout (?)
* privacy (?)
* member_id (index)
* team_id (index)
* project_manager_id (index)

## Teams table 
* name 
*  (index)