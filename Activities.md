<a id="top"></a>

# Activities

## Functions

* [`Discord_Activities_UpdateActivity`](#discord_activities_updateactivity)
* [`Discord_Activities_AcceptInvite`](#discord_activities_acceptinvite)
* [`Discord_Activities_ClearActivity`](#discord_activities_clearactivity)
* [`Discord_Activities_SendInvite`](#discord_activities_sendinvite)
* [`Discord_Activities_SendRequestReply`](#discord_activities_sendrequestreply)

## Async Event Types

* [`Discord_Activities_UpdateActivity`](#discord_activities_updateactivity-1)
* [`Discord_Activities_AcceptInvite`](#discord_activities_acceptinvite-1)
* [`Discord_Activities_ClearActivity`](#discord_activities_clearactivity-1)
* [`Discord_Activities_SendInvite`](#discord_activities_sendinvite-1)
* [`Discord_Activities_SendRequestReply`](#discord_activities_sendrequestreply-1)

## Data Types

* [`Activity`](#activity)
* [`ActivityData`](#activitydata)
* [`ActivityTimestamps`](#activitytimestamps)
* [`ActivityAssets`](#activityassets)
* [`ActivityParty`](#activityparty)
* [`ActivitySecrets`](#activitysecrets)

## Constants

* [`Discord_ActivityType`](#discord_activitytype)
* [`Discord_ActivityActionType`](#discord_activityactiontype)
* [`Discord_ActivityJoinRequestReply`](#discord_activityjoinrequestreply)

<br />
<br />

# Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_UpdateActivity

Sets a user's presence in Discord to a new activity.

This is an asynchronous function that will trigger the [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished, after which you can use the following functions.

> __:information_source: INFO__ It is possible for users to hide their presence on Discord (User Settings -> Game Activity). Presence set through this SDK may not be visible when this setting is toggled off.

> __:warning: IMPORTANT__ This has a rate limit of 5 updates per 20 seconds.

### Syntax

```gml
Discord_Activities_UpdateActivity(activityData)
```

|Argument|Type|Description|
|---|---|---|
|activityData|[ActivityData](#activitydata) [struct](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Structs.htm)|The data to be applied to the user's activity|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_UpdateActivity`](#discord_activities_updateactivity-1)

### Example

```gml
Discord_Activity_UpdateActivity({
   state: "Creating Games",
   type: Discord_Activity_Type_Playing,
   details: "Details...",
   smallImage: "mySmallImageName",
   smallText: "mySmallText",
   largeImage: "myLargeImageName",
   largeText: "myLargeText"
});
```

The code sample above saves the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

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

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_AcceptInvite

Accepts a game invitation from a given userId.

This is an asynchronous function that will trigger the [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished, after which you can use the following functions.

### Syntax

```gml
Discord_Activities_AcceptInvite(userId)
```

|Argument|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the user who invited you|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_AcceptInvite`](#discord_activities_acceptinvite-1)

### Example

```gml
Discord_Activities_AcceptInvite(userId);
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_ClearActivity

Clears a user's presence in Discord to make it show nothing.

This is an asynchronous function that will trigger the [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished, after which you can use the following functions.

### Syntax

```gml
Discord_Activities_ClearActivity()
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_ClearActivity`](#discord_activities_clearactivity-1)

### Example

```gml
Discord_Activities_ClearActivity();
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendInvite

Sends a game invite to a given user. If you do not have a valid activity with all the required fields, this call will error. See [Activity Action Field Requirements](https://discord.com/developers/docs/game-sdk/activities#activity-action-field-requirements) for the fields required to have join and spectate invites function properly.

### Syntax

```gml
Discord_Activities_SendInvite(userId, type, content)
```

|Argument|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the id of the user to invite|
|type|[ActivityActionType](#discord_activityactiontype)|marks the invite as an invitation to join or spectate|
|content|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|a message to send along with the invite|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_SendInvite`](#discord_activities_sendinvite-1)

### Example

```gml
Discord_Activities_SendInvite(otherUserId, Discord_ActivityActionType_Join, "Come join my awesome game!")
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendRequestReply

Sends a reply to an Ask to Join request.

This is an asynchronous function that will trigger the [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished, after which you can use the following functions.

### Syntax

```gml
Discord_Activities_SendRequestReply(userId, requestReply)
```

|Key|Datatype|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The user id of the person who asked to join|
|reply|[`ActivityJoinRequestReply`](#discord_activityjoinrequestreply)|No, Yes or Ignore|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_SendRequestReply`](#discord_activities_sendrequestreply-1)

### Example

```gml
Discord_Activities_SendRequestReply(otherUserId, Discord_ActivityJoinRequestReply_Yes);
```

<br />
<br />

---

# Async Event Types

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_UpdateActivity

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_UpdateActivity"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_AcceptInvite

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_AcceptInvite"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_ClearActivity

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_ClearActivity"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendInvite

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_SendInvite"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendRequestReply

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_SendRequestReply"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

# Data Types

## ActivityData

|Field|Type|Description|
|---|---|---|
|state|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The state of the user activity.|
|type|[ActivityType](#discord_activitytype)|The type of the user activity.|
|details|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The details of the user activity.|
|smallImage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's small image asset value (see [Activity Asset Image](https://discord.com/developers/docs/topics/gateway-events#activity-object-activity-asset-image)).|
|smallText|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's small image tooltip.|
|largeImage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's larger image asset value (see [Activity Asset Image](https://discord.com/developers/docs/topics/gateway-events#activity-object-activity-asset-image)).|
|largeText|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's larger image tooltip.|

## Activity

The `Activity` struct contains information about a user's current activity, including the application ID, name of the application, current party status, what the player is currently doing, timestamps, assets to display on the player's profile, party information, and secret passwords for joining and spectating the player's game.

|Key|Datatype|Description|
|---|---|---|
|applicationId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Your application ID. This is a read-only field.|
|name|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the application. This is a read-only field.|
|state|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's current party status.|
|details|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|What the player is currently doing.|
|timestamps|[ActivityTimestamps](#activitytimestamps)|Helps create elapsed/remaining timestamps on a player's profile.|
|assets|[ActivityAssets](#activityassets)|Assets to display on the player's profile.|
|party|[ActivityParty](#activityparty)|Information about the player's party.|
|secrets|[`ActivitySecrets`](#activitysecrets)|Secret passwords for joining and spectating the player's game.|
|instance|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this activity is an instanced context, like a match.|

## ActivityTimestamps

The `ActivityTimestamps` struct is used to create elapsed/remaining timestamps on a player's profile. It contains two fields: `Start` and `End`, both of which are Unix timestamps.

|Key|Datatype|Description|
|---|---|---|
|startTimestamp|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp - send this to have an "elapsed" timer|
|endTimestamp|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp - send this to have a "remaining" timer|

## ActivityAssets

The `ActivityAssets` struct contains assets to display on a player's profile, including both large and small images and corresponding hover text.

|Key|Datatype|Description|
|---|---|---|
|largeImage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key for the large image asset|
|largeText|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text to display when hovering over the asset|
|smallImage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key for the small image asset|
|smallText|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text to display when hovering over the asset|

## ActivityParty

The `ActivityParty` struct contains information about the player's party, including a unique identifier and party size.

|Key|Datatype|Description|
|---|---|---|
|partyId|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for this party|
|size|[Struct](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Structs.htm).[PartySize](#partysize)|Info about the size of the party|

## PartySize

The `PartySize` struct contains information about the size of a party, including both the current size and maximum possible size.

|Key|Datatype|Description|
|---|---|---|
|currentSize|[int32](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The current size of the party.|
|maxSize|[int32](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The max possible size of the party.|

## ActivitySecrets

The `ActivitySecrets` struct contains secret passwords for joining and spectating the player's game, as well as a unique hash for the given match context.

|Key|Datatype|Description|
|---|---|---|
|match|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|unique hash for the given match context|
|join|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|unique hash for chat invites and Ask to Join|
|spectate|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|unique hash for Spectate button|

# Constants

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_ActivityType

This represents the type of a user activity and is to be used with [`Discord_Activities_UpdateActivity`](#discord_activities_updateactivity).

|Constant|Value|Description|
|---|---|---|
|Discord_ActivityType_Playing|0|Represents the playing activity type; useful when user is playing games.|
|Discord_ActivityType_Streaming|1|Represents the streaming activity type; useful when user is streaming on discord, twitch or other platforms.|
|Discord_ActivityType_Listening|2|Represents the listening activity type; useful when user is listening to music on spotify or other platforms.|
|Discord_ActivityType_Watching|3|Represents the watching activity type; useful when user is watching their favorite shows.|
|Discord_ActivityType_Custom|4|Represents any custom activity type|
|Discord_ActivityType_Competing|5|Represents the competing activity type|

<br />
<br />

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_ActivityActionType

This represents the type of activity action and is to be used with [`Discord_Overlay_OpenActivityInvite`](Overlay#discord_overlay_openactivityinvite).

|Constant|Value|Description|
|---|---|---|
|Discord_ActivityActionType_Join|1|Represents the action of joining an activity.|
|Discord_ActivityActionType_Spectate|2|Represents the action of spectating an activity.|

<br />
<br />

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_ActivityJoinRequestReply

The `ActivityJoinRequestReply` enum provides options for how to respond to a user's request to join an activity.

|Constant|Value|Description|
|---|---|---|
|Discord_ActivityJoinRequestReply_No|0|Do not join|
|Discord_ActivityJoinRequestReply_Yes|1|Join|
|Discord_ActivityJoinRequestReply_Ignore|2|Ignore the join request|

<br />
<br />
