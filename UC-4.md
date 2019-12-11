# The system is showing the users instructions on what to do.

### Related requirements
[UC-1](https://github.com/ottmartens/mentor-client/wiki/UC-1) | [UC-2](https://github.com/ottmartens/mentor-client/wiki/UC-2) | [UC-3](https://github.com/ottmartens/mentor-client/wiki/UC-3) | [UC-5](https://github.com/ottmartens/mentor-client/wiki/UC-5)

### Related issues
[#74](../issues/74)

### Initiating actor
Mentor/mentee/member of the working group

### Actor’s goal
To register an account and eventually create/apply to be in a mentor group [mentee/mentor] or do admin activities [member of the working group]

### Participating actors
System

### Preconditions
The system provides the necessary interfaces.

### Postconditions
The mentor/mentee/member of the working group has registered an account, filled out their profile and knows what to do next.

### Flow of events for main success scenario
Initiating actor opens the main webpage and clicks on the “register” button

Initiating actor is presented with an interface for registering an account.

There are instructions on the registering page on what the user should do.

Initiating actor enters their data and clicks the “register” button.

The system stores the account data in the database.

The user’s account is verified and they log in.

They are redirected to their profile, where there are instructions explaining that they must fill out their profile before 
they can do anything else.

### Alternative scenario
Initiating actor opens the main webpage and clicks on the “register” button

Initiating actor is presented with an interface for registering an account.

There are no instructions on any pages.