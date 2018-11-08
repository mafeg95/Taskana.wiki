## Users table 

|   	|   	|   	|   	|   	|
|---	|---	|---	|---	|---	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
* id 
* password_digest
* username (index)
* email (index)
* session_token (index)
* timestamp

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