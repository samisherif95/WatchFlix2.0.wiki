Our components are organized as follows:

* `Root`
  + `App`
    * `Navbar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render component with the NavBar at the top:

* `/`
   * `HomePage`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/browse`
   * `VideoIndex`
* `/browse/:videoId`
   * `videoplayer`
* `/browse/TvShows`
   * `tvshow`
* `/browse/Movies`
   * `movie`
* `/browse/my-list`
   * `mylist`


