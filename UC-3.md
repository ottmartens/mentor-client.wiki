# The working group verifies mentees and mentors.

### Related requirements
[UC-1](https://github.com/ottmartens/mentor-client/wiki/UC-1) | [UC-2](https://github.com/ottmartens/mentor-client/wiki/UC-2) | [UC-4](https://github.com/ottmartens/mentor-client/wiki/UC-4) | [UC-5](https://github.com/ottmartens/mentor-client/wiki/UC-5)

### Related issues
[#99](../issues/99) [#101](../issues/101) [#74]

### Initiating actor
A member of the working group

### Actor’s goal
Verifying mentees and mentors to confirm the accounts ownership.

### Participating actors
Mentees, Mentors, System

### Preconditions
Mentors and mentees have registered an account.

The system has stored the data of mentees and mentors in the database.

The system provides an interface for verifying mentees and mentors.

### Postconditions
Verified users get to log in and follow further steps to create/apply to be in a mentor group.

Declined users’ accounts are deleted.

### Flow of events for main success scenario
A member of the working group logs in and goes to the “verify” page.

They are presented with an interface to verify mentors and mentees.

They choose to either accept or decline a user.

The users’ is account is deleted from the database if they are declined.

### Alternative scenario
A member of the working group logs in and goes to the “verify” page.

They are presented with an interface to verify mentors and mentees.

They choose to either accept or decline a user.

The users’ is account is not deleted from the database if they are declined and they take the next steps to eventually 
create/apply to be in a mentor group.

### [UI screen](https://invis.io/E3UCQW8R2P5#/388116950_Mentor-Mentee_Verify_View)