# PRJ566 - Project Proposal

**Team 2 Members:**
Benson Wong, James Flynn Boyer, Liam Christopher Martin and Raguraam Sivanandha

Brief description of system you are proposing. Please include your research reference (contacts, etc.):
Describe the business application your want to develop in a few short sentences.
The application is a web-based whiteboard app for collaborative ideation, it allows multiple users to work together remotely and share ideas, concepts and illustrations with one another.

The purpose is to make collaboration for a project as simple and easy to do as possible without needing users to be together in a room physically and not require additional software or applications to enhance collaboration. In example the application will provide all the primary tools needed for users to interact and exchange resources with one another. 

## Design:
The user interface of the application will be minimalistic and functional so that it is not complicated or difficult to use by users. The application interface should not hinder the collaborative process of teams or groups, rather it should allow teams work together freely and intensively, without distraction.

## Key Technologies:
1. WebRTC: 
    - An api that enables browsers to utilize voice, video and file sharing capabilities. Web applications can now allow users to communicate with one other without needing to install additional plugins or software, modern browsers have support for real-time communications built in (1, 3).
    - Browsers that currently support WebRTC (2):
  Chrome 23
  Chrome 28 for Android
  Firefox 22
  Opera 18

1. HTML5 Canvas
1. Javascript/jQuery


## Please explain why you feel there is a need or market for this system:

+ There is a growing demand for open collaboration between people and newer technology have emerged that allows for teams to work together remotely, where they no longer have to collaborate in one physical location.

+ In particular through the use of modern browser technologies, individuals can now communicate without the need to install additional software or tools in order to work together remotely, they simply need to have browser enabled device and a connection to the internet. 

+ One specific business case can be that small companies, such as startups, can acquire  individual talent and skills remotely to collaborate and contribute to the company without needing these individuals to relocate. Thus small companies can now hire talent that would otherwise not be possible for them, due to distance or the costs of relocating potential employees is too high. Furthermore the added benefit of   
working remotely from ones home can also be an added incentive for high demand potential employees.

### The key features of the application:
+ Whiteboard Canvas that users can draw, write and prototype on together
+ Chat box for them to communicate with one another using text messages
+ Toolbox that contains drawing tools that enable them to draw various shapes, diagrams, choose colours, fonts, etc.
+ Allows user to invite other users or teammates to their own whiteboard room
+ Ability to remove another users contributions on the main whiteboard
+ Templates of pictures / shapes that you can place on the whiteboard canvas
+ Options to allow for Picture importing / exporting

### Notes:
**Admin user:** the user who created the whiteboard session

**User:** any user in the room that is not the admin

**Room:** an instance of the whiteboard app

**Room list:** A list of rooms that have been made public when they were created, if they are private they do not show up on server list

**Muted / Globally muted:** When a user(Jeff) is muted by another user(john), Jeffs whiteboard contributions and messages are not seen by john. When a user(Jeff) is globally muted, No user in the room can see Jeffs contributions or messages

This is a very basic mockup of what we want to include in our project, More detailed diagrams will be seen below in the functionality diagrams.

**Demo whiteboard:** 
Will allow guests to test out drawing on our whiteboard before they register or log in. 

**Create Room:** 
This will be a page that allows the user to create a whiteboard session and specify host parameters (Password, public/private, session name, Max amount of people to join)
Also an option will allow you to create the server in Spectator mode which will not allow any users to contribute unless you allow it via user panel described below.

**Room List:**
A list of Rooms that were set to public when created, Allows for name search, and filtering options(Empty,Full,password Protected) and sort options(Alphabetical by name (ascending / descending), Amount of users(ascending/descending))

Note:   _You can be active in a room as an admin or as a user._

**Whiteboard Canvas:**
This feature is the primary area where users can draw, write and illustrate concepts to other teammates. The whiteboard will be shared amongst all the present users in the room and each user can contribute to the whiteboard if the admin user allows it.

**Chat Textbox:**
Since collaboration involves communication, it would be ideal to have a separate area where users can send messages to one another. This allows for users to comment on whiteboard contributions.

**Toolbox:**
The toolbox allows users to choose between different drawing utensils, shapes, colours, fonts, etc. so that they can better communicate and illustrate their ideas and concepts.
Tools in the toolbox would include Freehand drawing tool, color palette, eraser, Cut and paste and a separate section for templates which you can drag from the toolbox and drop onto the whiteboard canvas.
The toolbox will have a button that will display the Options menu described below

**User panel Section:**
This UI feature is where the users will be able to view other users who are part of the room with options to mute them, friend them or send them a private message. Users can also view their friend list here with options to invite friends to the room. For admin users they will have additional options to kick, ban, or globally mute any user, also admins can change users permissions to make another user an admin.


**Room options:**
+ These will include exiting the room/returning to room list
+ Allow for admin to change size of room, change room password, change if room is private or public.

**Picture options:**
+ Export current canvas to Local hard drive as a picture file
+ Export current canvas to Imgur / other Image hosting site, this will return an image link.
+ Import picture: This will allow you get an Image from your local system or from a web link and place it on the whiteboard canvas.

**Functionality Diagrams:**
+ Green boxes specifies options that Users and Admins will have, Gold boxes specify options that only the Admin will have.

User Panel Functionality:

Toolbox Functionality:

Options Functionality:

### **Specific Scenario 1:** The user creates a new whiteboard session and invites other users to his session.

**Assumptions:** The user has already registered and has logged into his or her account on the application. The user is in a room, which is simply an empty Whiteboard, Toolbox, Chat box, User panel and options sections.

+ The main user chooses a few users who are active on the Other Users section and invites them to join his whiteboard session.
+ Each user who enters the session will be indicated as active and all other users of the current session will see this.
+ The newly added users are now free to draw and contribute to the whiteboard


### **Specific Scenario 2:** The user removes another user’s contributions from the main whiteboard canvas.

**Assumptions:** The user who created the whiteboard session has invited another teammate on to the session and has given him permission to draw on the whiteboard. The teammate has logged in and is present in the whiteboard session.  Both participants of the session are in the main screen with an empty whiteboard. 

+ The user chooses a text box tool from the Toolbox and draws a text box in the middle of the whiteboard. He proceeds to type in some text as a bulleted list.
+ The other participant chooses a Marker option from the Toolbox and proceeds to cross off an entry in the list the user had created.
+ The user clicks on the participant’s User name in the User panel and removes participant’s previous contribution.
+ The list item that had been marked off by the participant is restored to the state that the user had originally created.


**Resources:**
+ http://www.html5rocks.com/en/tutorials/webrtc/basics/
+ http://en.wikipedia.org/wiki/WebRTC
+ http://en.wikipedia.org/wiki/Canvas_element






