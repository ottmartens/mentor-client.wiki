Code Review:

Front-end: 
I think that front-end is very well done and as far as I could see I couldn’t find any mistakes, bugs or bad practices. I was mostly looking for code smells: unused imports, calculations not in separate variables, unused lines of code and bad indentation however I couldn’t find any of those. There were some cases of using a values property not in a separate variable, such as !user.name in ProtectedRoute.tsx however it was only used twice so I wouldn’t count that as bad practice. There was also an instance of a line of code being too long on MentorGroupList.tsx on line 43 but it’s really not that bad and I wouldn’t consider it bad practice.
Overall the front-end part is easy to read and not difficult at all. There weren’t any bugs and nothing that I would change.

Back-end:
 I did the same method here as I did in the front-end part. In the controllers part i see a lot of utils.respond lines in all the controllers, wouldn’t it be possible to make a function that just takes the message as a variable, also messages in a list maybe.  Other than that I don’t see any mistakes or bad practice. Code is easy to read and looks good. 

Installation Test:

Its fine, very simple and easy to set up and understand also the instructions are there for anyone who wants to run this app in their local machine.


Bugs:

1st scenario:

Registering an account, no password confirmation ( i have butterfingers i would like to have that personally) 
Password confirmation added

Lets me enter a .txt file as my profile picture. 

**Profile Picture can only be an image file**

My "eriala" can be anything

**The "eriala" field had been made into a dropdown option**

My "õppeaasta" can be anything

**The "õppeaasta" field has been made into a dropdown option**

My name can have other characters that aren’t letters for example “-”

**The names can still include other characters, we didn't think it's that big of an issue**

After those things are done none of the other views work and it redirects me back to “minu profiil” it also lets me log out

**Now it redirects to an informational view where it tells the user to join a group, after which it redirects the user to the "all groups" view**

Then i log in and i see the groups none of which i can join :(

**Groups are joinable**

Edit: So when i click join group maybe have a popup which says request sent or something so i know that it’s not a bug
Success notations added, button is disabled when the request is sent

“Minu mentorgrupp” view just has infinite loading time at this point

**"Minu mentorgrupp" view is fixed**

“Tegevused” doesn’t load

**"Tegevused" view has been added and is working just fine**

Fix: Add a bunch of if sentences to fix image , maybe “õppeaasta” as calendar field and “eriala” as a list to choose from

2nd scenario:

I close localhost and run npm start again

Now i register a legit account as a mentor add my info and click “salvesta muudatused” 

When i try to redirect from the navbar it just brings me back to “minu profiil” with these error messages in console

https://i.imgur.com/YXJ5G7g.png

**Navbar redirects to the right views**

Now i register a second account as a mentor which i also have to relogin to see groups and other views.

I sent a mentor group request to my first account then i went to my first account and accepted it. It worked mentor group created.

Now i made another new account because i forgot my 10 minute email. This time i made a really long e-mail which also i consider a bug.

**Character limit added to the email**

Also i would do e-mail confirmation because it would take me like 30 LOC in python to crash your server and send you infinite new accounts.

**Email confirmation has not been added**

Then i send a group join request to my own made group. Then i went back to a mentor account and i accepted it and it works fine.

Fix: Email: add a max length to email field. This isn’t really a bug but more of a suggestion to add email confirmation. Don’t know about console issues, maybe they aren’t there in the final build and only in my own localhost. 

PS: I know some of these were already known bugs just wrote it down.

Acceptance test:

UC1: Works

UC1.2: Works as far as I can tell from my testing

UC2: Works as far as I can tell from my testing

UC3: Doesn’t work as far as I can tell from my testing

UC4: Semi-works after registering it redirects to profile page but from there there aren’t any confirmations or guides

UC5: Works

UC6: Works

UC7: Works

UC8: Works

UC9: Works

UC10: Works

UC11: Works

UC12-21: Not able to access activities page

UC22-23: No admin privileges



