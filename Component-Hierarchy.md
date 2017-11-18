## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * SideNavBar
    * MainPage
* Splash
  * Session Form
  * Footer

## Splash

### Routes

* /welcome 

### State

* session

### Components

* Splash
  * Logo
  * SessionFormContainer
    * SessionForm
    * GoogleOAuthAlternativeButton
    * SignUpAlternativeButton
    * DemoAlternativeButton
  * Footer
   * FooterLinksContainer
     * FooterLinks
 
   

## NavBar

* NavBar
  * TaskOptionsContainer
    * TaskOptions
      * MyTasksButton
      * NewTaskButton
  * SearchBar
  * UserOptionsContainer
    * UpgradeButton
    * UserProfile
      * WorkplaceToggle
      * UpgradeButton
      * ProfileSettings
        * EditProfileForm
      * LogoutButton

## SideNavBar

* SideNavBar
  * Logo
  * TeamsContainer
    * TeamMemberLinks
    * InviteNewMember
    * EditTeamForm
  * ProjectsContainer
   * NewProjectButton
   * ProjectLinks

## MainApp

* MainApp
  * MainAppHeader
  * MyTasksListContainer
    * TaskListHeader
      * NewTaskButton
    * TaskListContainer
      * TaskList
        * TaskListIndex
          * ToggleCompletionButton
          * UpdateAssigneeButton
          * UpdateDueDateButton
  * ProjectTasksListContainer
    * TaskListHeader
      * NewTaskButton
      * ProjectMembersContainer
        * ProjectMemberLinks
    * TaskListContainer
      * TaskList
        * TaskListIndex
          * ToggleCompletionButton
          * UpdateAssigneeButton
          * UpdateDueDateButton
  * TaskDetailContainer
    * TaskDetailHeader
      * UpdateAssigneeButton
      * UpdateDueDateButton
    * TaskDetailsContainer
      * TaskName
      * TaskDescription 
    * SubtaskListContainer
      * SubtaskList
        * SubtaskListIndex
          * ToggleCompletionButton
          * UpdateAssigneeButton
          * UpdateDueDateButton



