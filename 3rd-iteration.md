We have finalized our core use case (All scenarios leading up to a completion of a mentor group)

***

## Release notes

### Added
* Authentication with session management
* Role-specific navigation with navbar component
* User profile view with profile editing, profile picture upload
* Visual improvements (in layout, loader component, gradient background, etc)
* Field validators to all inputs
* Mentor group profile view, with profile editing

### Fixed
* Overall flow of the client, such as dynamically updating user data, etc
* Mentorgroup view has better visuals
* Mentorgroup list view now displays users without an avatar
* All users have a default avatar now
* Views are not optimized for desktop aswell

### Known bugs
* When profile is updated, the navbar user info does not automatically update without refreshing
* After uploading the image you need to refresh the page to see the new image
* You can see views that you are not suppouse to see(mentors see finding co-mentor view after having found a mentor etc)
***


**Automated tests** are running and can be seen in our **Contiuous Integration** environment [here](http://167.71.64.237:8080/blue/organizations/jenkins/mentor-server/activity)`

Our **requirements** can be seen [here](https://github.com/ottmartens/mentor-client/wiki/Functional-Requirements) and [here](https://github.com/ottmartens/mentor-client/wiki/Non-Functional-Requirements)

Our **scope** is detailed [here](https://github.com/ottmartens/mentor-client/wiki/Project-plan,-Scope)


