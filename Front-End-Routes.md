# Frontend Routes
Our components are organized as follows:
## Components
* App
  * NavBar
  * SideBar
  * (Main components)
  * Footer

The following routes, defined in App, will render components between SideBar and Footer

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/goals`
  * `GoalsIndex`
    * `GoalsIndexItem`

* `/goals`
  * `GoalsForm`

* `/comments/:goalId`
  * `CommentComponent`
  * `CommentIndex`
    * `CommentIndexItem`
