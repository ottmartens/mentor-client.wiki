# Mentors and mentees filling out their profile

### Related requirements

[UC-1](https://github.com/ottmartens/mentor-client/wiki/UC-1) | [UC-3](https://github.com/ottmartens/mentor-client/wiki/UC-3) | [UC-4](https://github.com/ottmartens/mentor-client/wiki/UC-4) | [UC-5](https://github.com/ottmartens/mentor-client/wiki/UC-5)

### Related issues
[#54](../issues/54) [#71](../issues/71) [#74](../issues/74)

### Initiating actor
Mentor/mentee

### Actor’s goal
Filling out their profile so they could create/apply to be in a mentor group.

### Participating actors
System, members of the working group

### Preconditions
The system provides an interface for entering information to the initiating actors’ profile.

There is a profile already registered for the initiating actor.

A member of the working group has verified the initiating actor's profile.

### Postconditions
The data of the profile is stored in a database.

### Flow of events for main success scenario
Initiating actor logs in and goes to their profile.

Initiating actor clicks the “edit profile” button.

Initiating actor is presented with an interface for editing their profile.

Initiating actor enters their data and clicks the “done” button.

The system stores the account data in the database and redirects the user to their profile view, where the data is edited.

### Alternative scenario
I Flow of events for main success scenario

Initiating actor logs in and goes to their profile.

Initiating actor clicks the “edit profile” button.

Initiating actor is presented with an interface for editing their profile.

Initiating actor enters their data and clicks the “done” button.

The system does not store the account data in the database and redirects the user to their profile view, where the data is not edited.

### [UI screen](https://invis.io/ZNUCQVY2YA3#/388410025_Edit_Profile_View)