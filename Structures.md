# Structures

## Activity

The Activity struct contains information about a user's current activity, including the application ID, name of the application, current party status, what the player is currently doing, timestamps, assets to display on the player's profile, party information, and secret passwords for joining and spectating the player's game.

|Field|Type|Description|
|---|---|---|
||||

## Presence

The Presence struct contains information about a user's current online status and activity.

|Field|Type|Description|
|---|---|---|
|Status||The user's current online status.|
|Activity||The user's current activity, if any.|



## Relationship

The Relationship structure returned by the following functions:

  * [`Discord_Relationships_Get`](Functions#discord-relationships-get)
  * [`Discord_Relationships_GetAt`](Functions#discord-relationships-get-at)

  contains information about the user with whom the connected user has a relationship. The structure includes the user's username, avatar, user ID, whether they are a bot or not, and their discriminator.

  The "username" field contains the username of the user, which is the name displayed on their profile and in chat messages. The "avatar" field contains the URL of the user's avatar image. The "userId" field contains the unique user ID assigned by Discord. The "bot" field is a boolean value indicating whether the user is a bot account or a human user. The "discriminator" field contains the four-digit number that appears after the username, used to distinguish between users with the same username.

  Here is a table summarizing the fields in the "relationship" structure and their meanings:

|Field|Type|Description|
|---|---|---|
|type|[Discord_RelationshipType](Constants#discord_relationshiptype)|The username of the user, which is the name displayed on their profile and in chat messages.|
|user|User|The user the relationship is for.|
|presence|

## User

This extension has functions that return a data structure containing information about a Discord user.

  * [`Discord_User_GetCurrentUser`](Functions#discord_users_getcurrentuser)
  * [`Discord_User_GetCurrentUser`](Functions#discord_users_getuser)
  * [`Discord_Relationship_GetAt`](Functions#discord_relationships_getat)
  * [`Discord_Relationship_Get`](Functions#discord_relationships_get)

|Field|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID assigned to the user by Discord.|
|username|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The username of the user, which is the name displayed on their profile and in chat messages.|
|discriminator|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The four-digit number that appears after the username, used to distinguish between users with the same username.|
|avatar|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The hash of the user's avatar image.|
|bot|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|A boolean value indicating whether the user is a bot account or a human user.|

## ActivityData

|Field|Type|Description|
|---|---|---|
|state|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The state of the user activity.|
|type|[ActivityType](Constants#discord_activitytype)|The type of the user activity.|
|details|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The details of the user activity.|
|smallImage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's small image asset value (see [Activity Asset Image](https://discord.com/developers/docs/topics/gateway-events#activity-object-activity-asset-image)).|
|smallText|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's small image tooltip.|
|largeImage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's larger image asset value (see [Activity Asset Image](https://discord.com/developers/docs/topics/gateway-events#activity-object-activity-asset-image)).|
|largeText|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's larger image tooltip.|