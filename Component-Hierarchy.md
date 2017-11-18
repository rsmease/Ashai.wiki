## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * SideNavBar
    * MainPage
* Splash
  * Session Form
  * Footer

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
  * TaskListContainer
    * TaskListHeader
      * NewTaskButton
    * TaskListContainer
      * TaskList
        * TaskListIndex
          * ToggleCompletionButton
          * UpdateAssigneeButton
          * UpdateDueDateButton



