## Prerequisites
### Config File
A config file is needed to run the bot without errors. The config file is included in the .gitignore because some of these fields contain potentially sensitive information, like the bot access token. Begin by creating a new JSON file called `config.json` in the project's root directory. The following information needs to be provided in the configuration file:

```
{
	"token": "<botaccesstoken>",
	"roleChannel": "<rolechannelid>",
	"generalChannel": "<generalchannelid>",
	"adminList": ["<adminID1>", "<adminID2>", "<adminID3>"],
	"prefix": "!"
        "dbusername": "<databaseusername>",
	"dbpassword": "<databasepassword>" 
}
```
* **token:** The token field is where you put your bot access token, found [here](https://discord.com/developers/applications).<br>
* **roleChannel:** the role channel is the ID of the dedicated role text channel. This specifies where the role messages will be displayed for users to react to.<br>
* **generalChannel:** The general channel field is the ID of the general chat text channel, this is needed when a user has their DM's closed and the bot needs to ping that user. <br>
* **adminList:** The admin list field is an array that contains a list of all the server admin IDs. This is used when a user requests a custom role and the bot sends a role request for the admins to approve.<br>
* **prefix:** The prefix field specifies the symbol used for commands. For example, if you wish to have commands be issued with an exclamation point in front, `!command`, the prefix will be "!". This can also be changed to "/".<br>
* **dbusername:** The username that is used to access the MongoDB database.<br>
* **dbpassword:** The password that is used to access the MongoDB database.<br>
