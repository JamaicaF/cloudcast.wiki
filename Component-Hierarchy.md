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

## Cloudcast Show Page:
**Components:** CloudcastContainer, Cloudcast header component, Cloudcast description component

## Cloudcast Playback Progress Bar:
**Components:** ProgressBarContainer, Cloudcast image/info component, Progressbar component, Volume component

## User/DJ Profile Page:
**Components:** UserProfileContainer, user header component, user bio component, user's cloudcast components

_User show components repeated for each listed show._

## Edit User Profile Form:
**Components:** EditUserProfileContainer, EditUserProfileForm

## Audio Upload Form:
**Components:** AudioUploadContainer, AudioUploadForm

## Audio Submission Form:
**Components:** AudioSubmissionContainer, AudioSubmissionForm

_Form is reused for Cloudcast edits._



