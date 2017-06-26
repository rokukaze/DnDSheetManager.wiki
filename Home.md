# DnDSheetManager

## Database Query
### Campaign Query

To query campaign details, visit the URL /campaign/<campaign name>. The campaigns collection in the database have unique keys of **campaign**(campaign name), and **dungeonMaster**(a player in the database), hence the URL will eventually be updated to specify the **campaign**, and **dungeonMaster**.

### Player Query
To query player details, visit the URL /player/<player name>. The players collection in the database has a unique key of **player**(player name), hence no changes are seen in the future regarding the query URL.

### Character Query
To query character details, visit the URL /character/<character name>. The characters collection in the database has unique keys of **name**(character name), **player**, and **campaign**, hence the URL will eventually be updated to specify the **name**, **player**, and **campaign**.

## Database Insert
Inserts are done by uploading(HTTP PUT) text files with contains a JSON dictionary. Uploading to a collection is specified by the **command** field of the dictionary.

### Command: add-campaign
To add a campaign, the **command** field must be set to **add-campaign**. The attributes of the campaign is specified by **campaignInfo** dictionary inside the **info** field. The dictionary of **campaignInfo** must include a unique combination of **campaign**(campaign name), and **dungeonMaster**(player name) fields. 

`{"command":"add-campaign","info":{"campaignInfo":{"campaign":<campaign name>, "dungeonMaster":<player name>}}}`

### Command: add-player
To add a player, the **command** field must be set to **add-player**. The attributes of the player is specified by the **playerInfo** dictionary inside the **info** field. The dictionary of **playerInfo** must include a unique **player** (player name) value.

`{"command":"add-player","info":{"playerInfo":{"player":<player name>}}}`

### Command: add-character
To add a character, the **command** field must be set to **add-character**. The attributes of the player is specified by the **characterInfo** dictionary inside the **info** field. The **info** field must also contain **playerInfo**, and **campaignInfo** fields specifying the player and campaign the character belongs to. The new character being added must contain a unique combination of **name**, **player**, and **campaign** fields.

`{"command":"add-character","info":{"characterInfo":{"name":<character name>,<attribute field>:<attribute value>},"playerInfo":{"player":<player name>},"campaignInfo":{"campaign":<campaign name>}}}`