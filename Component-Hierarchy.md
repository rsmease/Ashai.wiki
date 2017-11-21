## Summary
* Root
  * Splash Page
    * Session Form
    * Footer
  * Main App
    * Navigation Bar
    * Side Navigation Bar
    * Main Application

## Splash

### Routes

* `/login `
* `/signup`

### State

* `session`

### Components

* Splash
  * `Logo`
  * `SessionFormContainer`
    * `SessionForm`
    * `GoogleOAuthAlternativeButton`
    * `SignUpAlternativeButton`
    * `DemoAlternativeButton`
  * Footer
    * `FooterLinksContainer`
      * `FooterLinks`
 
## NavBar

### Routes

* `/app`

### State

* `ui`
* `session`

### Components

* NavBar
  * `TaskOptionsContainer`
    * `TaskOptions`
      * `MyTasksButton`
      * `NewTaskButton`
  * `UserOptionsContainer`
    * `UpgradeButton`
    * `UserProfile`
      * `WorkplaceToggle`
      * `UpgradeButton`
      * `ProfileSettings`
        * `EditProfileForm`
      * `LogoutButton`

## SideNavBar

### Routes 

* `/app`

### State

* `session`
* `teams`
* `projects`
* `ui`

### Components

* SideNavBar
  * `Logo`
  * `ToggleSideBarButton`
  * `TeamsContainer`
    * `TeamMemberLinks`
    * `InviteNewMember`
    * `EditTeamForm`
  * `ProjectsContainer`
   * `NewProjectButton`
   * `ProjectLinks`

## MainApp

### Routes 

* `/app`
* `/app/tasks`
* `/app/tasks/:id`
* `/app/projects/:id`
* `/app/teams/:id`

### State

* `tasks`
* `projects`
* `teams`
* `session`

### Components

* MainApp
  * `MainAppHeader`
  * `MyTasksListContainer`
    * `TaskListHeader`
      * `NewTaskButton`
    * `TaskListContainer`
      * `TaskList`
        * `TaskListIndex`
          * `ToggleCompletionButton`
          * `UpdateAssigneeButton`
          * `UpdateDueDateButton`
  * `ProjectTasksListContainer`
    * `TaskListHeader`
      * `NewTaskButton`
      * `ProjectMembersContainer`
        * `ProjectMemberLinks`
    * `TaskListContainer`
      * `TaskList`
        * `TaskListIndex`
          * `ToggleCompletionButton`
          * `UpdateAssigneeButton`
          * `UpdateDueDateButton`
  * `TaskDetailContainer`
    * `TaskDetailHeader`
      * `UpdateAssigneeButton`
      * `UpdateDueDateButton`
    * `TaskDetailsContainer`
      * `TaskName`
      * `TaskDescription` 
    * `SubtaskListContainer`
      * `SubtaskList`
        * `SubtaskListIndex`
          * `ToggleCompletionButton`
          * `UpdateAssigneeButton`
          * `UpdateDueDateButton`



