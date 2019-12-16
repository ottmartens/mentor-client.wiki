## Release notes

### Added

All functionality related to activites

* Mentors can now add completed activities to their mentorgroup
* Mentors can either select from predetermined activities made by working group or make a custom one
* Working group can determine the amount of points each activity gives
* Working group can grade and either accept or reject completed activities
* All groups activities are now shown on their group page, also shows if the activity needs verifing, is verified or is rejected.
* You can see the activities that other groups have completed and are verified on their group's page.

---------------

* Users can now delete their account
* Registration now requires confirming your password
* Remade some profile info fields
* Working group can now verify users and modify whether registration is open for mentees and mentors
* Clicking on mentor's picture on the mentorgroup view now takes you to their profile page.
* Added language selection to your user view(supported languages are English and Estonian).

### Fixed

* Users seeing options in their navbar that they are not supposed to see
* Uploading an image now immediately updates the page
* Updating user info now automatically updates navbar info

### Known bugs

* Users can take part in the mentor program before their account has been verified

---------------------

### Testing the functionality

As a mentor you can:
* Register as a mentor
* Fill out your profile (including the picture. all registered users must go through this step!)
* If the testing is done alone, you may need to register another mentor account
* Send a join request through the find co-mentor button on the sidebar.
* Make a mentorgroup by accepting the request with the second mentor.
* Fill out your group's info.
* Invite a registered mentee
* Start adding activities through the activities on the sidebar.
* Select an activity that already exists or add a new custom one.
* Fill out the required fields and add a picture to complete the activity.
* See the newly completed activity on your groups page(initially it is completed, but unverified)
* Admin can verify your activity(marked by a green checkmark before it), or deny the activity(marked by a red x mark before it) and give a reason why it was denied.

As a mentee you can:
* Register as a mentee
* Fill out your profile
* Look for the mentorgroup that was just made
* Apply to join the group
* Wait for one of the mentors to accept you to the group
* Join the group and see your activities(probably in the beginning your group doesn't have any activities so wait for a mentor to add some)


### Continuous Integration
Our CI is running [here](http://167.71.64.237:8080/blue/organizations/jenkins/mentor-server/activity)

### Automated tests
There are automated tests running during deploys, which can be seen in our CI server. There are [end-to-end API tests and unit tests](https://github.com/ottmartens/mentor-server/tree/master/test), plus [front-end component render tests](https://github.com/ottmartens/mentor-client/tree/master/src/__tests__).
* [Example test run in our CI server](http://167.71.64.237:8080/blue/organizations/jenkins/mentor-server/detail/master/159/pipeline/17)

### Internal acceptance testing

In addition to automated tests, before release we conducted a manual testing session as well, where we tested each Use Case individually and separately from each to confirm if it is covered.

We tested every single use case. Here are the results:

[UC-1](https://github.com/ottmartens/mentor-client/wiki/UC-1): Mentees and mentors can register their accounts absolutely fine, registering for working group or admins is not available; admin account creation doesn't go through the app but through the back-end.

[UC-2](https://github.com/ottmartens/mentor-client/wiki/UC-2): Mentees and mentors have to fill out their profiles, before they are allowed to either create or join mentor-groups. Working as intended.

[UC-3](https://github.com/ottmartens/mentor-client/wiki/UC-3): Mentees and mentors profiles are up for confirmation by the working group but right now they are allowed to use the app without their profile being confirmed first. Declined users are not deleted but are given an opportunity to change their profile.

[UC-4](https://github.com/ottmartens/mentor-client/wiki/UC-4): After registration users are directed to fill their profile and after filling their profile users are directed to join or make a mentor-group.

[UC-5](https://github.com/ottmartens/mentor-client/wiki/UC-5): After registration users can view and edit their profile as they wish.

[UC-6](https://github.com/ottmartens/mentor-client/wiki/UC-6): Mentors can send join requests to other mentors when they aren't already in a mentorgroup to make new mentorgroups through a list, which has all the available mentors shown. Can send requests to multiple people at once.

[UC-7](https://github.com/ottmartens/mentor-client/wiki/UC-7): Mentees can see all formed mentorgroups and can apply to join them on the respective group's view.

[UC-8](https://github.com/ottmartens/mentor-client/wiki/UC-8): As per previous, mentees see a list of groups available to join when their profile has been filled.

[UC-9](https://github.com/ottmartens/mentor-client/wiki/UC-9): Mentees can send join requests to multiple groups at once. In this case they join the group which accepts their application first.

[UC-10](https://github.com/ottmartens/mentor-client/wiki/UC-10): Mentors see all mentees who have applied to join their group.

[UC-11](https://github.com/ottmartens/mentor-client/wiki/UC-11): Mentors can accept the mentee's application who has sent a join request.

[UC-12](https://github.com/ottmartens/mentor-client/wiki/UC-12): Working group can add new template activities that a mentorgroup can then complete.

[UC-13](https://github.com/ottmartens/mentor-client/wiki/UC-13): Working as intended. On the activities view, everyone can see the list of activities, that already exist.

[UC-14](https://github.com/ottmartens/mentor-client/wiki/UC-14): Each mentorgroup has their own page, where they can check on activities, but they can't post pictures on their own. All pictures need to be connected to an activity.

[UC-15](https://github.com/ottmartens/mentor-client/wiki/UC-15): As per previous, only mentors can add pictures and all pictures need to be connected to an activity. All past activities(and associated pictures) can be seen from the group page.

[UC-16](https://github.com/ottmartens/mentor-client/wiki/UC-16): Working group cannot competely remove a completed activity from the mentorgroup's page but can mark them as incomplete, which doesn't give the group points for the activity.

[UC-17](https://github.com/ottmartens/mentor-client/wiki/UC-17): Mentors can go to the activities page, click on a specific activity and fill in its details, after which it is presented on the groups page, and can be graded by the working group.

[UC-18](https://github.com/ottmartens/mentor-client/wiki/UC-18): Mentors can add custom activities, which have not been already added and after it has been added the working group can grade them.

[UC-19](https://github.com/ottmartens/mentor-client/wiki/UC-19): Working group can indeed specify the amount of points awarded for custom activities.

[UC-20](https://github.com/ottmartens/mentor-client/wiki/UC-20): Working group sees a list of completed but ungraded activities on their main page.

[UC-21](https://github.com/ottmartens/mentor-client/wiki/UC-21): Working group can approve and decline activities and custom activities and in the case of denies they can add a reason for denying the activity that mentors can also see.

[UC-22](https://github.com/ottmartens/mentor-client/wiki/UC-22): Working group doesn't see the list of mentorgroups on their landing page but can see them in a different view.

[UC-24](https://github.com/ottmartens/mentor-client/wiki/UC-24): Working group can modify whether mentees or mentors can register.

Known bugs: Mentees and mentors can make groups and join groups before their accounts are verified.

### Non-functional requirements verification
We conducted usability testing with five end users and gathered their feedback [here](https://github.com/ottmartens/mentor-client/wiki/User-feedbacks)

### Response to the peer-review.
[Our response to the peer-review](https://github.com/ottmartens/mentor-client/wiki/Peer-review-response)

### Collaboration infrastructure
[Front end repo](https://github.com/ottmartens/mentor-client)
[Back end repo](https://github.com/ottmartens/mentor-server)

### Meetings
[Meetings with the client](https://github.com/ottmartens/mentor-client/wiki/Meetings)