# Component Hierarchy with Wireframes

## Functional Component Heirarchy
* Root 
  * App
    * NavBar
    * MainPage

_NavBar appears on every page. There is no document footer. 
Playback progress bar pops up during first play, then persists throughout user session._

## NavBar
* NavBarContainer
  * Components:
    * UploadButton, SessionContainer + SessionDropdown
      * State: session    
      
## Session
* SessionFormContainer
  * Components:  
    * SessionForm
      * State: errors.login

_SessionForm reused for signup and login. All other components (including NavBar) are grayed out._

## Cloudcasts:
* MainPage + CloudcastIndexContainer
  * State: cloudcasts, users
  * Components: 
    * CloudcastIndexItem
      * State: cloudcasts[:id], users[:id]

* CloudcastShowContainer
  * State: cloudcasts[:id], users[:id]
  * Components: 
    * CloudcastHeader, CloudcastDescription

* CloudcastPlaybackProgressBar
  * State: cloudcasts[:id], users[:id]
  * Components:
    * CloudcastInfoItem, ProgressBar

* AudioUploadContainer
  * State: cloudcasts[:id], users[:id]
  * Components:
    * AudioUploadForm
      * State: errors.uploadForm

* AudioSubmissionContainer
  * State: cloudcasts[:id], users[:id]
  * Components: 
    * AudioSubmissionForm
      * State: errors.submissionForm

_Form is reused for Cloudcast edits._

## Users:
* UserShowContainer
  * State: cloudcasts[:id], users[:id]
  * Components: 
    * UserHeader, UserBio, UserCloudcastItem
      * State: cloudcasts[:id], users[:id]

* UserEditProfileContainer:
  * State: session
  * Components: 
    * EditUserProfileForm
      * State: errors.profileForm