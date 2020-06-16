# Frontend Routes

Our components are organized as follows:
* Root
  * GroveProvider
    * Router
      * App
        * NavBar
        * (main component goes here)

The following routes, defined in App, will render components after the NavBar.
* /
  * PlantList
    * PlantCard
* /login
  * Login
* /signup
  * Signup
* /account
  * EditUser
* /new
  * NewPlant
* /edit
  * EditPlant
* /details/:plantId
  * PlantDetail