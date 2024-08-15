<a id="top"></a>

# **Activities**

**Discord SDK:** [Activities](https://discord.com/developers/docs/developer-tools/game-sdk#activities)

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [Discord_Activities_UpdateActivity](activities#discord_activities_updateactivity)
* [Discord_Activities_AcceptInvite](activities#discord_activities_acceptinvite)
* [Discord_Activities_ClearActivity](activities#discord_activities_clearactivity)
* [Discord_Activities_SendInvite](activities#discord_activities_sendinvite)
* [Discord_Activities_SendRequestReply](activities#discord_activities_sendrequestreply)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [Activity](activities#activity)
* [ActivityTimestamps](activities#activitytimestamps)
* [ActivityAssets](activities#activityassets)
* [ActivityParty](activities#activityparty)
* [ActivitySecrets](activities#activitysecrets)
* [PartySize](activities#partysize)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [Discord_ActivityType](activities#discord_activitytype)
* [Discord_ActivityActionType](activities#discord_activityactiontype)
* [Discord_ActivityJoinRequestReply](activities#discord_activityjoinrequestreply)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Activities_UpdateActivity

**Discord Function:** [UpdateActivity](https://discord.com/developers/docs/developer-tools/game-sdk#updateactivity)

This function sets a user's presence in Discord to a new activity.

> [!NOTE]
>
>  It is possible for users to hide their presence on Discord (User Settings -> Game Activity). Presence set through this SDK may not be visible when this setting is toggled off.

> [!WARNING]
>
>  This has a rate limit of 5 updates per 20 seconds.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Activities_UpdateActivity(activity)
> ```

|Argument|Type|Description|
|----|----|----|
|activity|[Activity](activities#activity)|The data to be applied to the user's activity|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Activities_UpdateActivity"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br>

**Example:**

```gml
identifier = Discord_Activity_UpdateActivity({
   state: "Creating Games",
   type: Discord_Activity_Type_Playing,
   details: "Details...",
   smallImage: "mySmallImageName",
   smallText: "mySmallText",
   largeImage: "myLargeImageName",
   largeText: "myLargeText"
});
```
The code sample above saves the identifier that can be used to differentiate between two requests in the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Activity_UpdateActivity")
{
    if (async_load[? "result"] == Discord_OK)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
        show_debug_message(async_load[? "type"] + " failed!");
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Activities_AcceptInvite

**Discord Function:** [AcceptInvite](https://discord.com/developers/docs/developer-tools/game-sdk#acceptinvite)

This function accepts a game invitation from a given userId.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Activities_AcceptInvite(userId)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the user who invited you|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Activities_AcceptInvite"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br>

**Example:**

```gml
Discord_Activities_AcceptInvite(userId);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Activities_ClearActivity

**Discord Function:** [ClearActivity](https://discord.com/developers/docs/developer-tools/game-sdk#clearactivity)

This function clears a user's presence in Discord to make it show nothing.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Activities_ClearActivity()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Activities_ClearActivity"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br>

**Example:**

```gml
Discord_Activities_ClearActivity();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Activities_SendInvite

**Discord Function:** [SendInvite](https://discord.com/developers/docs/developer-tools/game-sdk#sendinvite)

This function sends a game invite to a given user. If you do not have a valid activity with all the required fields, this call will error. See [Activity Action Field Requirements](https://discord.com/developers/docs/game-sdk/activities#activity-action-field-requirements) for the fields required to have join and spectate invites function properly.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Activities_SendInvite(userId, type, content)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the ID of the user to invite|
|type|[Discord_ActivityActionType](activities#discord_activityactiontype)|marks the invite as an invitation to join or spectate|
|content|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|a message to send along with the invite|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Activities_SendInvite"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br>

**Example:**

```gml
Discord_Activities_SendInvite(otherUserId, Discord_ActivityActionType_Join, "Come join my awesome game!");
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Activities_SendRequestReply

**Discord Function:** [SendRequestReply](https://discord.com/developers/docs/developer-tools/game-sdk#sendrequestreply)

This function sends a reply to an Ask to Join request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Activities_SendRequestReply(userId, reply)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID of the person who asked to join|
|reply|[Discord_ActivityJoinRequestReply](activities#discord_activityjoinrequestreply)|`Discord_ActivityJoinRequestReply_No`, `Discord_ActivityJoinRequestReply_Yes` or `Discord_ActivityJoinRequestReply_Ignore`|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Activities_SendRequestReply"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|Whether|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|the current request was successful or not.|

<br>

**Example:**

```gml
Discord_Activities_SendRequestReply(otherUserId, Discord_ActivityJoinRequestReply_Yes);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_ActivityType

**Discord Enum:** [ActivityType Enum](https://discord.com/developers/docs/developer-tools/game-sdk#activitytype-enum)

This represents the type of a user activity and is to be used with [`Discord_Activities_UpdateActivity`](#discord_activities_updateactivity).

<br>

|Member|Description|
|----|----|
|`Discord_ActivityType_Playing`|0 Represents the playing activity type; useful when user is playing games.|
|`Discord_ActivityType_Streaming`|1 Represents the streaming activity type; useful when user is streaming on discord, twitch or other platforms.|
|`Discord_ActivityType_Listening`|2 Represents the listening activity type; useful when user is listening to music on Spotify or other platforms.|
|`Discord_ActivityType_Watching`|3 Represents the watching activity type; useful when user is watching their favorite shows.|
|`Discord_ActivityType_Custom`|4 Represents any custom activity type|
|`Discord_ActivityType_Competing`|5 Represents the competing activity type|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_ActivityActionType

**Discord Enum:** [ActivityActionType Enum](https://discord.com/developers/docs/developer-tools/game-sdk#activityactiontype-enum)

This represents the type of activity action and is to be used with [`Discord_Overlay_OpenActivityInvite`](Overlay#discord_overlay_openactivityinvite).

These constants are referenced by the following functions:

* [Discord_Activities_SendInvite](activities#discord_activities_sendinvite)
* [Discord_Overlay_OpenActivityInvite](overlay#discord_overlay_openactivityinvite)

<br>

|Member|Description|
|----|----|
|`Discord_ActivityActionType_Join`|1 Represents the action of joining an activity.|
|`Discord_ActivityActionType_Spectate`|2 Represents the action of spectating an activity.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_ActivityJoinRequestReply

**Discord Enum:** [ActivityJoinRequestReply Enum](https://discord.com/developers/docs/developer-tools/game-sdk#activityjoinrequestreply-enum)

This enum provides options for how to respond to a user's request to join an activity.

These constants are referenced by the following functions:

* [Discord_Activities_SendRequestReply](activities#discord_activities_sendrequestreply)

<br>

|Member|Description|
|----|----|
|`Discord_ActivityJoinRequestReply_No`|0 Do not join|
|`Discord_ActivityJoinRequestReply_Yes`|1 Join|
|`Discord_ActivityJoinRequestReply_Ignore`|2 Ignore the join request|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Activity

**Discord Struct:** [Activity Struct](https://discord.com/developers/docs/developer-tools/game-sdk#activity-struct)

The `Activity` struct contains information about a user's current activity, including the application ID, name of the application, current party status, what the player is currently doing, timestamps, assets to display on the player's profile, party information, and secret passwords for joining and spectating the player's game.

This struct is referenced by the following functions:

* [Discord_Activities_UpdateActivity](activities#discord_activities_updateactivity)

This struct is referenced by the following structs:

* [Presence](users#presence)

<br>

|Member|Type|Description|
|----|----|----|
|applicationId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Your application ID. This is a read-only field.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the application. This is a read-only field.|
|state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's current party status.|
|details|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|What the player is currently doing.|
|timestamps|[ActivityTimestamps](activities#activitytimestamps)|Helps create elapsed/remaining timestamps on a player's profile.|
|assets|[ActivityAssets](activities#activityassets)|Assets to display on the player's profile.|
|party|[ActivityParty](activities#activityparty)|Information about the player's party.|
|secrets|[ActivitySecrets](activities#activitysecrets)|Secret passwords for joining and spectating the player's game.|
|instance|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this activity is an instanced context, like a match.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ActivityTimestamps

**Discord Struct:** [ActivityTimestamps Struct](https://discord.com/developers/docs/developer-tools/game-sdk#activitytimestamps-struct)

The `ActivityTimestamps` struct is used to create elapsed/remaining timestamps on a player's profile. It contains two fields: `startTimestamp` and `endTimestamp`, both of which are Unix timestamps.

This struct is referenced by the following structs:

* [Activity](activities#activity)

<br>

|Member|Type|Description|
|----|----|----|
|startTimestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp - send this to have an "elapsed" timer|
|endTimestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp - send this to have a "remaining" timer|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ActivityAssets

**Discord Struct:** [ActivityAssets Struct](https://discord.com/developers/docs/developer-tools/game-sdk#activityassets-struct)

The `ActivityAssets` struct contains assets to display on a player's profile, including both large and small images and corresponding hover text.

This struct is referenced by the following structs:

* [Activity](activities#activity)

<br>

|Member|Type|Description|
|----|----|----|
|largeImage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key for the large image asset|
|largeText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text to display when hovering over the asset|
|smallImage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key for the small image asset|
|smallText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text to display when hovering over the asset|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ActivityParty

**Discord Struct:** [ActivityParty Struct](https://discord.com/developers/docs/developer-tools/game-sdk#activityparty-struct)

The `ActivityParty` struct contains information about the player's party, including a unique identifier and party size.

This struct is referenced by the following structs:

* [Activity](activities#activity)

<br>

|Member|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for this party|
|size|[PartySize](activities#partysize)|Info about the size of the party|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# PartySize

**Discord Struct:** [PartySize Struct](https://discord.com/developers/docs/developer-tools/game-sdk#partysize-struct)

The `PartySize` struct contains information about the size of a party, including both the current size and maximum possible size.

This struct is referenced by the following structs:

* [ActivityParty](activities#activityparty)

<br>

|Member|Type|Description|
|----|----|----|
|currentSize|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current size of the party.|
|maxSize|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The max possible size of the party.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ActivitySecrets

**Discord Struct:** [ActivitySecrets Struct](https://discord.com/developers/docs/developer-tools/game-sdk#activitysecrets-struct)

The `ActivitySecrets` struct contains secret passwords for joining and spectating the player's game, as well as a unique hash for the given match context.

This struct is referenced by the following structs:

* [Activity](activities#activity)

<br>

|Member|Type|Description|
|----|----|----|
|match|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|unique hash for the given match context|
|join|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|unique hash for chat invites and Ask to Join|
|spectate|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|unique hash for Spectate button|

<br>