# Requirements
### Team Info:
* Matthew Grist
* Kolten Sinclair

### Vision Statement
The goal of this discord bot is to automate the assignment of roles within our ACM Chapters discord channel. This has become an issue as our discord channel has surpassed 100 users and the number of corresponding ACM members and discord usernames is impossible to keep track of. So as programmers, we decided to create our own role bot that can give members basic roles, such as student, tutor, faculty, etc... However, we also are offering roles like _ACM Member_, which requires us to refer to a database of our current ACM Chapter members and look up their numbers. 

### Feature List:
* A specific text channel, called a role channel, will list all of the possible roles the discord guild has to offer. 
* In the role channel, a user can use a specific reaction to the message and the bot will send a message to the user with further instructions.
* Provide a role menu for the user's position associated with the club, their pronouns, classification, education status, and interests.
* If the user is an ACM member, they will react with the respective emoji and the bot will send the user a direct message. The user will then reply with their ACM number and if the user's ACM number is in the database, they are granted the role.

### Architecture
* JavaScript and more specifically Node.js is the language that is used to create the bot.
* Discord.js was the library used to interact with the Discord application.

