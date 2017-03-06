# Introduction
This guideline acts as the official document to follow in your projects. Udacity reviewers will use this guide to grade your projects(along with the respective rubrics). All Android apps that you code in your projects should meet the criteria listed below. For a more detailed set of rules to assess the basic quality of your apps with, refer to [this link](https://developer.android.com/distribute/essentials/quality/core.html).

# Visual Design and User Interaction
## Standard Design
- App does not redefine the expected function of a system icon (such as the Back button).
- App does not redefine or misuse Android UI patterns, such that icons or behaviors could be misleading or confusing to users.
## Navigation
- App supports standard system Back button navigation and does not make use of any custom, on-screen "Back button" prompts.
- All dialogs are dismissible using the Back button.
- Pressing the Home button at any point navigates to the Home screen of the device.
# Functionality
## Permissions
- App does not redefine or misuse Android UI patterns, such that icons or behaviors could be misleading or confusing to users.
- App does not request permissions to access sensitive data or services that can cost the user money, unless related to a core capability of the app.
## User/App State
- App correctly preserves and restores user or app state, that is , student uses a bundle to save app state and restores it via onSaveInstanceState/onRestoreInstanceState. For example,
- When a list item is selected, it remains selected on rotation.
- When an activity is displayed, the same activity appears on rotation.
- User text input is preserved on rotation.
- Maintains list items positions on device rotation.
- When the app is resumed after the device wakes from sleep (locked) state, the app returns the user to the exact state in which it was last used.
- When the app is relaunched from Home or All Apps, the app restores the app state as closely as possible to the previous state.
# Performance and Stability
## Stability
- App does not crash, force close, freeze, or otherwise function abnormally on any targeted device.
# Google Play
## Content Policies
- All content is safe for work content.
- App adheres to the [Google Play Store App policies](https://play.google.com/about/developer-content-policy/).
- App’s code follows standard Java/Android Style Guidelines.