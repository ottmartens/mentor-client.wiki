

Our application is hosted [here](http://167.71.64.237:3000) with the backend [here](http://167.71.64.237:8000/api/health)

[Here is a link to Jenkins](http://167.71.64.237:8080/blue/organizations/jenkins/mentor-server/activity/), our CI/CD tool

Detailed requirements in the form of the use cases can be found in the side menu, or accessed from [here](https://github.com/ottmartens/mentor-client/wiki/Functional-Requirements)

Our UI mockups are presented in [Invision here](https://invis.io/2GUCRJC9BCJ)

Information about the scope can be found in the project plan wiki page.

Core functionality flow:
 1. Navigate to the [register page](http://167.71.64.237:3000/register)
 2. Sign up as a mentee
 3. Be redirected into the mentor groups view
 4. Click on a mentor group to view it's details
 5. See the detailed information about a mentor group
 6. Click the apply button to request joining it
 7. Refresh the page and you can now see the request(the user has no name or profile picture yet cause we have not implemented profile info)
 8. Accept or reject the request
 9. If you accept the request, after refreshing the page you can see yourself as a accepted mentee

Release notes:
 * [Login](http://167.71.64.237:3000/login) and [registering](http://167.71.64.237:3000/register) supported 
 * Mentor groups view visible [here](http://167.71.64.237:3000/mentor-group-list)
 * Mentor groups can be requested to join, if logged in as a mentee
 * Mentor groups can see join requests
 * Mentors can accept or reject requests(at the moment anyone can do it)

 Known bugs:

  * No feedback provided for the user whether the actions succeeded.
  * Mentor group details view only accessible after registering as a mentee
  * Views not optimized for desktop use, only mobile
  * MentorgroupView returns a null error when there are no accepted mentees in the group

Collaboration infrastructure:
    [Here is a link to our board](https://github.com/ottmartens/mentor-client/projects/1)
