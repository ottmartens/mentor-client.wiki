# A mentor forms a mentor group with another mentor.

### Related requirements
[UC-7](https://github.com/ottmartens/mentor-client/wiki/UC-7) | [UC-8](https://github.com/ottmartens/mentor-client/wiki/UC-8) | [UC-9](https://github.com/ottmartens/mentor-client/wiki/UC-9) | [UC-10](https://github.com/ottmartens/mentor-client/wiki/UC-10) | [UC-11](https://github.com/ottmartens/mentor-client/wiki/UC-11)

### Related issues
[#27](../issues/27) [#38](../issues/38) [#39](../issues/39) [#48](../issues/48) [#49](../issues/49) [#59](../issues/59) 

### Initiating actor
Mentor 

### Actor’s goal
To create a mentor group

### Participating actors
System

### Preconditions
The system provides an interface for creating a mentor group.

### Postconditions
The data of the created mentor group is stored in the database.

Mentees can view the created mentor group in the list of mentor groups that are taking applications for new mentees.

### Flow of events for main success scenario
The mentor logs in and goes to the “create mentor group” page.

The mentor is presented with an interface for creating a mentor group.

The mentor enters the data necessary for creating a group, including at least 1 email for a co-mentor.

The system stores the data in the database.

The co-mentor receives an invitation to the group as an email and accepts.

Mentees can view the group in the list of mentor groups that are taking applications for new mentees and can apply to be in it.

### Alternative scenario
The mentor logs in and goes to the “create mentor group” page.

The mentor is presented with an interface for creating a mentor group.

The mentor enters the data necessary for creating a group, including at least 1 email for a co-mentor.

The system does not store the data in the database.

The co-mentor does not receive an invitation.

Mentees can’t view the group in the list of mentor groups that are taking applications for new mentees.

### [UI-screen](https://invis.io/GSUCQX5BNAH#/388068640_Create_Mentorgrupp_View)