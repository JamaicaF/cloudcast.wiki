# Component Hierarchy with Wireframes

## Functional Component Heirarchy
* `Root` 
  * `App`
    * `NavBar`
    * `MainPage`

`NavBar` appears on every page. There is no document footer. 
`PlaybackProgressBar` pops up during first play, and persists throughout user session.

## NavBar
* `NavBarContainer`
  * Components:
    * `UploadButton`, `SessionContainer` + `SessionDropdown`
      * State: `session`    
      
## Session
* `SessionFormContainer`
  * Components:  
    * `SessionForm`
      * State: `errors.login`

`SessionForm` reused for signup and login. All other components (including `NavBar`) are grayed out.
![](https://i.imgur.com/FwxKBVF.jpg)

## Cloudcasts:
* `MainPage` + `CloudcastIndexContainer`
  * State: `cloudcasts`, `users`
  * Components: 
    * `CloudcastIndexItem`
      * State: `cloudcasts[:id]`, `users[:id]`

* `CloudcastShowContainer`
  * State: `cloudcasts[:id]`, `users[:id]`
  * Components: 
    * `CloudcastHeader`, `CloudcastDescription`

* `PlaybackProgressBar`
  * State: `cloudcasts[:id]`, `users[:id]`
  * Components:
    * `CloudcastInfoItem`, `PlaybackItem`

* `AudioUploadContainer`
  * State: `cloudcasts[:id]`, `users[:id]`
  * Components:
    * `AudioUploadForm`
      * State: `errors.uploadForm`

![](https://i.imgur.com/nhi5tDe.jpg)

* `AudioSubmissionContainer`
  * State: `cloudcasts[:id]`, `users[:id]`
  * Components: 
    * `AudioSubmissionForm`
      * State: `errors.submissionForm`

`AudioSubmissionForm` is reused for Cloudcast edits.

## Users:
* `UserShowContainer`
  * State: `cloudcasts[:id]`, `users[:id]`
  * Components: 
    * `UserHeader`, `UserBio`, `UserCloudcastItem`
      * State: `cloudcasts[:id]`, `users[:id]`

* `UserEditProfileContainer`
  * State: `session`
  * Components: 
    * `EditUserProfileForm`
      * State: `errors.profileForm`