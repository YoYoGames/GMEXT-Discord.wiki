<a id="top"></a>

# Users

## Functions

* [`Discord_Users_GetCurrentUser`](#discord_users_getcurrentuser)
* [`Discord_Users_GetCurrentUserPremiumType`](#discord_users_getcurrentuserpremiumtype)
* [`Discord_Users_GetUser`](#discord_users_getuser)
* [`Discord_Users_SetCurrentUsername`](#discord_users_setcurrentusername)

## Data Types

* [`User`](#user)
* [`Presence`](#presence)

## Async Event TYpes

* [`Discord_Users_GetUser`](#discord_users_getuser-1)
* [`Discord_Users_OnCurrentUserUpdate`](#discord_users_oncurrentuserupdate)

## Constants

* [`Discord_PremiumType`](#discord_premiumtype)

# Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetCurrentUser

Fetch information about the currently connected user account.

### Syntax

```gml
Discord_Users_GetCurrentUser()
```

### Returns

> [User](#user)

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

Get the [PremiumType](#discord_premiumtype) for the currently connected user.

### Syntax

```gml
Discord_Users_GetCurrentUserPremiumType()
```

### Returns

> [Discord_PremiumType](#discord_premiumtype)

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

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_User_GetUser`](#discord_users_getuser-1)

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

# Data Types

## User

This extension has functions that return a data structure containing information about a Discord user.

  * [`Discord_User_GetCurrentUser`](#discord_users_getcurrentuser)
  * [`Discord_User_GetUser`](#discord_users_getuser)
  * [`Discord_Relationship_GetAt`](Relationships#discord_relationships_getat)
  * [`Discord_Relationship_Get`](Relationships#discord_relationships_get)

|Field|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID assigned to the user by Discord.|
|username|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The username of the user, which is the name displayed on their profile and in chat messages.|
|discriminator|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The four-digit number that appears after the username, used to distinguish between users with the same username.|
|avatar|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The hash of the user's avatar image.|
|bot|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|A boolean value indicating whether the user is a bot account or a human user.|


## Presence

The Presence struct contains information about a user's current online status and activity.

|Field|Type|Description|
|---|---|---|
|Status|[`UserStatus`](#discord_userstatus)|The user's current online status.|
|Activity|[Activity](Activities#activity)|The user's current activity, if any.|

<br />
<br />

# Async Event Types

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetUser

|Key|Datatype|Description|
|---|---|---|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_User_GetUser"|
|user|[User](Structures#user)|The user data|

<br />
<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_OnCurrentUserUpdate

This async event is triggered whenever the user struct of the currently connected user changes.

They may have changed their avatar, username, or something else.

|Key|Datatype|Description|
|---|---|---|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Users_OnCurrentUserUpdate"|

<br />
<br />

# Constants

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_UserStatus

The Status enum represents the online status of a user on Discord, including *Online*, *Offline*, *Idle*, and *DoNotDisturb*.

|Constant|Value|Description|
|---|---|---|
|Discord_UserStatus_Offline|0|The user is offline.|
|Discord_UserStatus_Online|1|The user is online.|
|Discord_UserStatus_Idle|2|The user is idle (i.e., away from keyboard or has been inactive for a certain amount of time).|
|Discord_UserStatus_DoNotDisturb|3|The user is in "do not disturb" mode, indicating that they do not want to be disturbed or receive notifications.|

<br />
<br />

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_PremiumType

The PremiumType enum describes the type of Nitro subscription a user has. It has the following values and descriptions: 

|Constant|Value|Description|
|---|---|---|
|Discord_PremiumType_None|0|Not a Nitro subscriber|
|Discord_PremiumType_Tier1|1|Nitro Classic subscriber|
|Discord_PremiumType_Tier2|2|Nitro subscriber|
|Discord_PremiumType_Tier3|3|Nitro Basic subscriber (formerly Nitro)|

<br />
<br />
