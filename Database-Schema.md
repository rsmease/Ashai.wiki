## users

|    column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| name  | string  | null: false |
| email  | string  | null: false, unique: true |
| password_digest  | string  | null: false |
| session_token  | string  | null: false |
| bio  | text  | |
| profile_image_url  | string | |

* user `has_many` tasks
* user `has_and_belongs_to_many` projects (owner_id)
* user `has_and_belongs_to_many' teams (owner_id)


## tasks

|    column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| creator_id  | integer  | null: false |
| project_id  | integer  | |
| assignee_id  | integer  | |
| parent_task_id  | integer  | |
| name  | string | null: false |
| description  | text  | |
| due_date | date | |
| completion_status | bool | null: false |

* task `belongs_to` project
* task `belongs_to` user

## projects

|    column name     |     data type     |    details    |
| ------------- | ------------- | ------------ |
| owner_id  | integer  | null: false |
| project_id  | integer  | |
| name  | string | null: false |
| description  | text  | |

* project `has_and_belongs_to_many` users (owner_id)
* project `has_many` tasks

## teams

|     column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| owner_id  | integer  | null: false |
| name  | string | null: false |
| description  | text  | |

* team `has_and_belongs_to_many` users (owner_id)

