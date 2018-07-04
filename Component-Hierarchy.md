# Component Hierarchy with Wireframes

* Root 
  * App
    * NavBar
    * MainPage

_NavBar appears on every page. There is no document footer. 
Playback progress bar pops up during first play, then persists throughout user session._

## StartPage:
**Components:** NavBar, Start container

## Signup/Login Forms:
**Components:**  SessionForm reused for signup and login

_All other components are grayed out._

## NavBar: 
**Components:** NavBarContainer, Navigation components, User dropdown menu

## Featured Cloudcasts Page:
**Components:** FeaturedContainer, cloudcast components

_Cloudcast components repeated for each listed show._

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

## Cloudcast Show Page:
**Components:** CloudcastContainer, Cloudcast header component, Cloudcast description component

## Cloudcast Playback Progress Bar:
**Components:** ProgressBarContainer, Cloudcast image/info component, Progressbar component, Volume component

