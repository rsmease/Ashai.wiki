 ```ruby
{
  entities: {
    users: {
      :name,
      :username,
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
      :parent_id
    },
    :projects {
      :project_owner_id,
      :description
    },
    :team {
      :team_owner_id,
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