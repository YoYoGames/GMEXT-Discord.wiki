<a id="top"></a>

# Core Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Core_Create

Initializes the Discord extension. If Discord is not running, it will:

  1. Close your game
  2. Open Discord
  3. Attempt to re-open your game

### Syntax

```gml
Discord_Core_Create(appId)
```

|Argument|Type|Description|
|---|---|---|
|appId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Application identifier|

### Returns

> N/A

### Example

```gml
Discord_Core_Create(appId);
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Core_RunCallbacks

Requests the extension instances to do work.

> __:warning: IMPORTANT__ It is imperative that this function is called at regular intervals to ensure that all the services offered by the SDK function optimally.

### Syntax

```gml
Discord_Core_RunCallbacks()
```

### Returns

> N/A

### Example

```gml
/// Step Event
Discord_Core_RunCallbacks();
```

<br />
<br />

---
# Images Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Images_Fetch

Prepares an image to later retrieve data about it.

### Syntax

```gml
Discord_Images_Fetch(userId, size)
```

|Argument|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the user whose avatar you want to get.|
|size|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The resolution at which you want the image (needs to be a power of 2)|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Images_Fetch`](Async_Event_Types#discord_images_fetch)

### Example

```gml
// Create Event /////////////////////////////////////////////

Discord_Images_Fetch(userId, 64)


// Async Event /////////////////////////////////////////////

if(async_load[?"result"] == Discord_OK)
switch(async_load[?"type"])
{
    case "Discord_Images_Fetch":
        
        // If user ids don't match bail
        if (userId != async_load[?"userId"]) exit;
        
        var buffer = async_load[?"buffer"]
    
        surf = surface_create(async_load[?"width"], async_load[?"height"])
        buffer_set_surface(buffer, surf, 0)
    
        buffer_delete(buffer);
        break;
}
```

The above code will show a code example.

<br />
<br />

---
# Overlay Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenActivityInvite

Opens the overlay modal for sending game invitations to users, channels, and servers. If you do not have a valid activity with all the required fields, this call will error. See [Activity Action Field Requirements](https://discord.com/developers/docs/game-sdk/activities#activity-action-field-requirements) for the fields required to have join and spectate invites function properly.

### Syntax

```gml
Discord_Overlay_OpenActivityInvite(activityActionType)
```

|Argument|Type|Description|
|---|---|---|
|value|[Discord_ActivityActionType](Constants#discord_activityactiontype)|What type of invite to send|

### Returns

> N/A

### Example

```gml
Discord_Overlay_OpenActivityInvite();
```

The code sample above triggers an activity invite overlay that can be listened for inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_OpenActivityInvite")
{
    if (async_load[? "result"] == 0)
    {
        show_debug_message("succeeded!");
    }
    else
    {
        show_debug_message("failed!");
    }
}
```

The code above matches the response against the correct event **type** and logs the success of the task.

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_IsEnabled

Check whether the user has the overlay enabled or disabled. If the overlay is disabled, all the functionality in this manager will still work. The calls will instead focus the Discord client and show the modal there instead.

### Syntax

```gml
Discord_Overlay_IsEnabled()
```

### Returns

> [bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

### Example

```gml
var _overlay_is_enabled = Discord_Overlay_IsEnabled();
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_IsLocked

Check if the overlay is currently locked or unlocked.

### Syntax

```gml
Discord_Overlay_IsLocked()
```

### Returns

> [bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

### Example

```gml
var _overlay_is_locked = Discord_Overlay_IsLocked();
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenGuildInvite

Opens the overlay modal for joining a Discord guild, given its invite code.

### Syntax

```gml
Discord_Overlay_OpenGuildInvite(code)
```

|Argument|Type|Description|
|---|---|---|
|code|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The server invitation code.|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Overlay_OpenGuildInvite`](Async_Event_Types#discord_overlay_openguildinvite)

### Example

```gml
identifier = Discord_Overlay_OpenGuildInvite();
```

The code sample above save the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_OpenGuildInvite")
if(async_load[? "identifier"] = identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```

The code above matches the response against the correct event **type** and logs the success of the task.

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenVoiceSettings

Opens the overlay widget for voice settings for the currently connected application. These settings are unique to each user within the context of your application. That means that a user can have different favorite voice settings for each of their games!

### Syntax

```gml
Discord_Overlay_OpenVoiceSettings()
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [Discord_Application_GetOAuth2Token](Async_Event_Types#discord_application_getoauth2token)

|Key|Type|Description|
|---|---|---|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Application_GetOAuth2Token"|

### Example

```gml
identifier = Discord_Overlay_OpenVoiceSettings();
```

The code sample above save the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_OpenVoiceSettings")
if(async_load[? "identifier"] = identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```

The code above matches the response against the correct event **type** and logs the success of the task.

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_SetLocked

Locks or unlocks input in the overlay. Calling `SetLocked(true)` will also close any modals in the overlay or in-app from things like IAP purchase flows and disallow input.

### Syntax

```gml
Discord_Overlay_SetLocked(value)
```

|Argument|Type|Description|
|---|---|---|
|value|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|`true`: locked or `false`: unlocked|

### Returns

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [](Async_Event_Types#discord_overlay_setlocked)

|Key|Type|Description|
|---|---|---|
|id|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous request ID|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Overlay_SetLocked"|

### Example

```gml
identifier = Discord_Overlay_SetLocked();
```

The code sample above save the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_SetLocked")
if(async_load[? "identifier"] = identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```

The code above matches the response against the correct event **type** and logs the success of the task.

<br />
<br />

---
# Relationships Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Filter

This function performs a query over the relationships of the current user selection only the ones that match the given type.

### Syntax

```gml
Discord_Relationships_Filter(type)
```

|Argument|Type|Description|
|---|---|---|
|type|[Discord_RelationshipType](Constants#discord_relationshiptype)|The type of relationship to filter when performing the query|

### Returns

> N/A

### Example

```gml
Discord_Relationship_Filter(Discord_RelationshipType_Friend);
count = Discord_Relationships_Count();
for(var a = 0 ; a < count ; a++)
{
    var struct = Discord_Relationships_GetAt(a);
    type = struct.type;
    username = struct.username;
    avatar = struct.avatar;
    id = struct.id;
    bot = struct.bot;
    discriminator = struct.discriminator;
    //Do something each loop with this information..
}
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Count

Get the number of relationships that match your previous query.

### Syntax

```gml
Discord_Relationships_Count()
```

### Returns

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)


### Example

```gml
Discord_Relationships_Filter(Discord_Relationship_Filter_Friend);
count = Discord_Relationships_Count();
for(var a = 0 ; a < count ; a++)
{
    var struct = Discord_Relationships_GetAt(a);
    type = struct.type;
    username = struct.username;
    avatar = struct.avatar;
    id = struct.id;
    bot = struct.bot;
    discriminator = struct.discriminator;
    //Do something each loop with this information..
}
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Get

Get the relationship between the current user and a given user by id.

### Syntax

```gml
Discord_Relationships_Get(userId)
```

|Argument|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|User identifier|

### Returns

> [Relationship](Structures#relationship) struct

### Example

```gml
var struct = Discord_Relationships_getAt(userId);
type = struct.type;
username = struct.username;
avatar = struct.avatar;
userId = struct.userId;
bot = struct.bot;
discriminator = struct.discriminator;
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_GetAt

Get the relationship at a given index when iterating over a list of relationships.

> __:warning: REQUIRES__ This function requires a previous call the function [Discord_Relationships_Filter](#discord_relationships_filter).

### Syntax

```gml
Discord_Relationships_GetAt(index)
```

|Argument|Type|Description|
|---|---|---|
|indx|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the relationship|

### Returns

> [Relationship](Structures#relationship) struct

### Example

```gml
Discord_Relationships_Filter(Discord_RelationshipType_Friend);
count = Discord_Relationship_Count()
for(var a = 0 ; a < count ; a++)
{
    var struct = Discord_Relationship_GetAt(a)
    type = struct.type
    username = struct.username
    avatar = struct.avatar
    userId = struct.id
    bot = struct.bot
    discriminator = struct.discriminator
   
    //Do something each loop with this information..
}
```

<br />
<br />

---
# Users Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetCurrentUser

Fetch information about the currently connected user account.

### Syntax

```gml
Discord_Users_GetCurrentUser()
```

### Returns

> [User](Structures#user)

### Example

```gml
struct = Discord_User_GetCurrentUser();
username = struct.username;
bot = struct.bot;
userId = struct.userId;
discriminator = struct.discriminator;
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetCurrentUserPremiumType

Get the [PremiumType](Constants#discord_premiumtype) for the currently connected user.

### Syntax

```gml
Discord_Users_GetCurrentUserPremiumType()
```

### Returns

> [Discord_PremiumType](Constants#discord_premiumtype)

### Example

```gml
switch(Discord_User_GetCurrentUserPremiumType())
{
   case Discord_PremiumType_None:
       show_debug_message("User is not a Nitro subscriber");
   break;

   case Discord_PremiumType_Tier1:
       show_debug_message("User has Nitro Classic");
   break;

   case Discord_PremiumType_Tier2:
       show_debug_message("User has Nitro");
   break;
}
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetUser

Get user information for a given id.

This is an asynchronous function that will trigger the [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished, after which you can use the following functions.

### Syntax

```gml
Discord_Users_GetUser(userId)
```

|Argument|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Identifier of the user|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_User_GetUser`](Async_Event_Types#discord_users_getuser)

### Example

```gml
Discord_Users_GetUser(userId);
```

The code sample above save the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_User_GetUser")
{
    if (async_load[? "result"] == Discord_OK)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
        show_debug_message(async_load[? "user"]);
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

## Discord_Users_SetCurrentUsername

Set the current user's username information.

### Syntax

```gml
Discord_Users_SetCurrentUsername(name)
```

|Argument|Type|Description|
|---|---|---|
|username|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new username to be applied to the current user.|

### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)

### Example

```gml
Discord_User_SetCurrentUsername("SuperUser");
```

The code sample above will update the current user's username.

<br />
<br />

---
# Activities Functions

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
|activityData|[ActivityData](Structures#activitydata) [struct](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Structs.htm)|The data to be applied to the users activity (see table below for allowed members)|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_UpdateActivity`](Async_Event_Types#discord_activities_updateactivity)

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

The code sample above save the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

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

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_AcceptInvite`](Async_Event_Types#discord_activities_acceptinvite)

### Example

```gml
Discord_Activities_AcceptInvite(userId);
```

The above code will show a code example.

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

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_ClearActivity`](Async_Event_Types#discord_activities_clearactivity)

### Example

```gml
Discord_Activities_ClearActivity();
```

The above code will show a code example.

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
|type|[ActivityActionType](Constants#discord_activityactiontype)|marks the invite as an invitation to join or spectate|
|content|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|a message to send along with the invite|

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_SendInvite`](Async_Event_Types#)

### Example

```gml
Discord_Activities_SendInvite(otherUserId, Discord_ActivityActionType_Join, "Come join my awesome game!")
```

The above code will show a code example.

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
Discord_Activities_SendRequestReply(userId,requestReply)
```

### Returns

> N/A

### Triggers

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Activities_SendRequestReply`](Async_Event_Types#discord_activities_sendrequestreply)

### Example

```gml
Discord_Activities_SendRequestReply(otherUserId, Discord_ActivityJoinRequestReply_Yes);
```

The above code will show a code example.

<br />
<br />

---
