## users

|    column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| name  | string  | null: false |
| email  | string  | null: false, unique: true |
| password_digest  | string  | null: false |
| session_token  | string  | null: false |
| bio  | text  | |
| profile_image_url  | string | |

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

## projects

|    column name     |     data type     |    details    |
| ------------- | ------------- | ------------ |
| owner_id  | integer  | null: false |
| project_id  | integer  | |
| name  | string | null: false |
| description  | text  | |

## teams

|     column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| owner_id  | integer  | null: false |
| name  | string | null: false |
| description  | text  | |

