# Users viewing and editing their own profile.

### Related requirements
[UC-1](https://github.com/ottmartens/mentor-client/wiki/UC-1) | [UC-2](https://github.com/ottmartens/mentor-client/wiki/UC-2) | [UC-3](https://github.com/ottmartens/mentor-client/wiki/UC-3) | [UC-4](https://github.com/ottmartens/mentor-client/wiki/UC-4)

### Related issues
[#35](../issues/35) [#40](../issues/40) [#54](../issues/54) [#68](../issues/68) [#69](../issues/69) [#84](../issues/84) [#88](../issues/88)

### Initiating actor
Mentor/mentee/member of the working group

### Actor’s goal
To view and edit their own account

### Participating actors
System

### Preconditions
The system provides an interface for entering information to the initiating actors’ profile.

There is a profile already registered for the initiating actor.

### Postconditions
The data of the profile is stored in a database.

### Flow of events for main success scenario
Initiating actor logs in and goes to their profile.

Initiating actor clicks the “edit profile” button.

Initiating actor is presented with an interface for editing their profile.

Initiating actor enters their data and clicks the “done” button.

The system stores the account data in the database and redirects the user to their profile view, where the data is edited.

### Alternative scenario

Initiating actor logs in and goes to their profile.

Initiating actor clicks the “edit profile” button.

Initiating actor is presented with an interface for editing their profile.

Initiating actor enters their data and clicks the “done” button.

The system does not store the account data in the database and redirects the user to their profile view, where the data is 
not edited.

### [UI screen](https://invis.io/NEUCQWTTK7Q#/386786533_Profile_View)