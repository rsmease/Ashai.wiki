# Routes

## HTML 

* `GET / StaticPagescontroller#root`

## API Endpoints 

### Users 

* `GET /api/users` -returns user information for session.currentUser display
* `POST /api/users` -posts new users to back end
* `PATCH /api/users/:id` -edits user content following submission of update profile form

### Tasks

* `GET /api/tasks` -returns all tasks (front end will filter)
* `POST /api/tasks` -posts new task to back end
* `SHOW /api/tasks/:id` -reveals detailed task information 
* `PATCH /api/tasks/:id` -edits task content following user edit

### Projects

* `POST api/projects` -posts new project to back end
* `SHOW api/projects/:id` -shows all tasks for current project
* `PATCH api/projects/:id` -edits project content following user edit
* `DELETE api/projects/:id` -removes project

##Frontend Routes

* `/` => redirects to `/app` if user is signed in; otherwise redirects to `/login`
* `/login` -signup page
* `/signup` -login page
* `/app` -main view of all current user's tasks
* `/app/task_id` -detailed view of specific task
* `/app/project` -view specific project 
* `/app/project/task_id` -detailed view of specific task in project view 

