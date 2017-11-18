## users

|    column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| name  | string  | null: false |
| email  | string  | null: false, unique: true |
| password_digest  | string  | null: false |
| session_token  | string  | null: false |
| bio  | text  | none |
| profile_image_url  | string | none |

## tasks

|    column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| creator_id  | integer  | null: false |
| project_id  | integer  | none |
| assignee_id  | integer  | none |
| parent_task_id  | integer  | none |
| name  | string | null: false |
| description  | text  | none |
| due_date | date | none |
| completion_status | bool | null: false |

## projects

|    column name     |     data type     |    details    |
| ------------- | ------------- | ------------ |
| owner_id  | integer  | null: false |
| project_id  | integer  | none |
| name  | string | null: false |
| description  | text  | none |

## teams

|     column name     |    data type    |    details    |
| ------------- | ------------- | ------------ |
| owner_id  | integer  | null: false |
| name  | string | null: false |
| description  | text  | none |

