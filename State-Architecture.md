 ```ruby
{
  entities: {
    users: {
      :name,
      :email,
      :password_digest,
      :session_token,
      :bio,
      :profile_image_url
    },
    tasks: {
      :creator_id,
      :project_id,
      :name,
      :due_date,
      :completion_status,
      :description,
      :assignee_id,
      :parent_task_id
    },
    :projects {
      :owner_id,
      :description
    },
    :team {
      :owner_id,
      :description
    }
  },
  sessions: {
    :session_token
    :current_user_id
  },
  root_interface: {
    :errors
    :loading
  }
}
```