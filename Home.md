# Wiki Tab
**Poker-Friends- CSCI 152 Spring 2021 Project**

**1. Introduction**

       1.1 Purpose

       1.2 Scope

       1.3 Overview

**2. Description**

       2.1 Product Components
       
               2.1.1 The Client
       
               2.1.2 The Server
       
               2.1.3 The Database

       2.2 Users

**3. Requirements**

       3.1 UI Requirements

       3.2 Functional Requirements

       3.3 Non-Functional Requirements

**4. Prioritization**

**5. Diagrams**

-----------------------------------------------------------------------

**1. INTRODUCTION**
-------------------

**1.1 Purpose**

Poker-Friends (or PF for short) is a mobile application that allows users to play Poker Texas Hold 'Em with friends and other players.
This wiki is a complete collection of requirements for the development of Poker-Friends. 
These requirements help in the development of the application by giving an outline of the 
priorities to be taken during different stages of development.

**1.2 Scope**

Poker-Friends will be an mobile game application that allows players/users to play Poker (Texas Hold 'Em rules) with others.
We want our mobile application to be aesthetically pleasing, easy to use, and overall fun in order to enhance the experience. 

The user will need to have access to an account in order to play. Username, password, and email required.
Users can create or join a game of Poker. This can be done through the friends list or the list of available games.
It should be noted that there is no actual real life transactions/betting of money involved. Only in-game currency or chips are used. 

**1.3 Overview**

Poker-Friends will be comprised of several technologies in a full stack setting. 
Those technologies being React Native, Firebase, and Expo.
Using these technologies, we will fully create our game, with all features listed in the Scope section (1.2).
We go into further details in the next section - Description.

 ## **2. DESCRIPTION**

***



**2.1 Product Components**

This is the basic layout of how users on PF will interact with the database (for friends list, leaderboard, and games).
![](https://cdn.discordapp.com/attachments/746152925704749236/773258526272651284/unknown.png)

**2.1.1 The Client**

The client is the mobile app game we created. This will be responsible for allowing users to
access features - playing Poker - on the app which will only be available after they have logged in.
The ability to access these features is done by a user interface which is implemented using
React Native (Javascript library). This will help our app development process become faster and easier, while creating an visually appealing app for users.

**2.1.2 The Server**

The server (Expo) is placed between the client (Poker-Friends) and the database (Firebase Realtime Database and Firestore). This is where user requests are handled.
This is done by using routes (getting and posting) that send and recieve information from the client to the server where 
our data is then saved in the database. When a user decides to login or register, this is sent to the 
server-side which is connected to the database. Same goes for the game itself and actions done there such as the total winnings and betting. The server will also handle any errors that become present and are redirected to the client if relevant. 

**2.1.3 The Database**

Firebase Realtime Database will be the database that holds the information regarding Poker games and users.
Firestore is used for the chat feature.
The user needs to authenticate themselves to access the stored user data in the database, and this is done
by signing in where we will compare the password in the database with the password they input in the front
end side (login screen of Poker-Friends). Developers of the app are able to alter or edit the stored data in the database if needed.


**Example Storage of user account & game information in Firebase Realtime Database:**

![](https://cdn.discordapp.com/attachments/746152925704749236/835641913322504292/unknown.png)


![](https://cdn.discordapp.com/attachments/746152925704749236/835641821165912115/unknown.png)


**Example User Register:**

![](https://cdn.discordapp.com/attachments/746152925704749236/835642959143764008/unknown.png)


**Example User Login:**

![](https://cdn.discordapp.com/attachments/746152925704749236/835643486027120680/unknown.png)

**2.2 Users**

The PF app will have users. The users have functionality 
that is provided through the client/app.Some examples include creating an account,
logging in, creating a game, joining a game, chatting in the game, playing the game, viewing account statistics, and changing/editing account infomration such as the username and password along with resetting the password.

## **3. Requirements**
-------------------

3.1 UI Requirements Landing, login, join game, game, account statistics, leadeboard screens etc.

ID: UIR1 Landing Screen
* Description: When the app starts the user can either login with an existing account or sign up to make an account on this screen.
* Rationale: The app needs a place to start somewhere and this is it.
* Dependency: N/A

ID: UIR2 Rules Screen/Pop-Up
* Description: A basic outline of how Poker Texas Hold Em is played - contains additional information via hyperlink.
* Rationale: For new players or users to get an understanding of the game before playing.
* Dependency: N/A

ID: UIR3 Sign Up Screen
* Description: A screen containing 3 forms to sign up: username, email, and password.
* Rationale: For new users to be able to use the app and sign in to play.
* Dependency: UIR1

ID: UIR4 Login Screen
* Description: A screen containing forms to login with an email and password. It also contains buttons to the forgot password and sign up screen.
* Rationale: For users to be able to login and play after signing up.
* Dependency: UIR1

ID: UIR5 Home Page
* Description: A screen containing several buttons to other places on the app. On screen information and buttons includes joining or continuing a game, creating a game, chip balance, rules, account stats, friends, account settings, and a log out button.
* Rationale: For users to navigate through the app and access different screens.
* Dependency: UIR4

ID: UIR6 Account Stats
* Description: A screen containing a user's information: wins, losses, win loss ratio, games played, current chip balance, life time earnings, life time losses.
* Rationale: For the user to be able to check the history their account in terms of games.
* Dependency: UIR5

ID: UIR7 Friends List
* Description: A screen containing information regarding friends. They can find friends via email, see friend requests, and who is on their friends list.
* Rationale: For the user to be able to see their friends and add them.
* Dependency: UIR5

ID: UIR8 Account Settings
* Description: A screen containing information to screens of password reset, change username, change email, and delete the account.
* Rationale: For the user to be able to do changes regarding their account.
* Dependency: UIR5

ID: UIR9 Password Reset
* Description: A screen containing a form requiring the email signed up with to reset the password.
* Rationale: For the user to be able to reset their password.
* Dependency: UIR8

ID: UIR10 Change Username
* Description: A screen containing a form requiring the newly desired username to change their username to that.
* Rationale: For the user to be able to change their username.
* Dependency: UIR8

ID: UIR11 Change Email
* Description: A screen containing a form requiring the newly desired email to change their email to that.
* Rationale: For the user to be able to do change their email.
* Dependency: UIR8

ID: UIR12 Delete Account
* Description: A screen containing a yes or no button prompt if they wish to delete their account.
* Rationale: For the user to be able to delete their account.
* Dependency: UIR8

ID: UIR13 Create Game
* Description: A screen containing required information to create a new game of Poker: the game name, a slider for the buy-in of chips, and the option for either a public or private game.
* Rationale: For the user to be able to create a game of Pokerand have others join in on it.
* Dependency: UIR5

ID: UIR14 Join Game
* Description: A screen containing a list of available games to join.
* Rationale: For the user to be able to join a game of Poker.
* Dependency: UIR5

ID: UIR15 Poker Game
* Description: The Poker Texas Hold Em game screen. It contains buttons for raise, call, fold, your hand, the board, other players' names or avatars, and the button to bring up chat.
* Rationale: For the user to be able to play a game of Poker.
* Dependency: UIR13 UIR14

ID: UIR16 Poker Game Chat
* Description: A chat window screen containing other players' chat messages and a form to enter your message along with a button to exit.
* Rationale: For the user to be able to talk to other players during the game.
* Dependency: UIR15


# 4. Prioritization
-------------------
The order of priority for Poker-Friends starts with establishing a functional landing page and several other screens, this 
means having a properly layed out design for the app. Screens included are: login, register, landing, account settings, friends, rules, and the game itself. Alongside the development of the app screens is the database. The database will be designed to hold both users and games information and displayed or sent to the client/front-end portion of Poker-Friends.

The next item in the list of priorities for PF will be the game itself (including visuals and logic). This includes all the functionality of playing Poker Texas Hold 'Em: blinds, betting, raising, calling, folding, leaving and joining the game, etc. Additionality, the ability to have more than one player in the game and the chatting feature are to be done too.

The final feature for Poker-Friends will be UI/UX polishing and minor tweaks to some of the functionality
of the app.

# 5. Diagrams
-------------------
### Use Case Diagram
![](https://cdn.discordapp.com/attachments/746152925704749236/835651889336680508/Poker_Friends_Use_Case_Diagram.png)

### Sequence Diagram: Playing Poker 
![](https://cdn.discordapp.com/attachments/746152925704749236/835652504943198218/Poker_Friends_Play_Sequence_Diagram.png)

### Wireframes
![](https://cdn.discordapp.com/attachments/746152925704749236/835652569443205120/Poker_Friends_Wire_Frames.png)