## Component Hierarchy

* `Root`
  * `App`
    * `Nav` - Log In, Sign Up, Sign Out
    * `Main` - Search Bar, "Hot & New Businesses", "Recent Activity"
    * `Footer` - Socials + Credit

***

+ `/`
  + `Main Page`

+ `/login`
  + `SessionForm`

+ `/signup`
  + `SessionForm`

+ `/users/:id`
  + `ProfileComponent`
    + `ReviewsIndex`

+ `/reviews/new`
  + `ReviewForm`

+ `/reviews/:id`
  + `ReviewShow`

+ `/reviews/:id/edit`
  + `ReviewForm`
