<a id="top"></a>

# **Users**

**Discord SDK:** [Users](https://discord.com/developers/docs/developer-tools/game-sdk#users)

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [Discord_Users_GetCurrentUser](users#discord_users_getcurrentuser)
* [Discord_Users_GetCurrentUserPremiumType](users#discord_users_getcurrentuserpremiumtype)
* [Discord_Users_GetUser](users#discord_users_getuser)
* [Discord_Users_SetCurrentUsername](users#discord_users_setcurrentusername)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [User](users#user)
* [Presence](users#presence)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [Discord_PremiumType](users#discord_premiumtype)
* [Discord_UserStatus](users#discord_userstatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Users_GetCurrentUser

**Discord Function:** [GetCurrentUser](https://discord.com/developers/docs/developer-tools/game-sdk#getcurrentuser)

This function fetches information about the currently connected user account.

<br>

**Syntax:**

> ```gml
> Discord_Users_GetCurrentUser()
> ```

<br>

 <br>

<br>

**Returns:**

> [User](users#user)

<br>

**Example:**

```gml
var _struct = Discord_User_GetCurrentUser();
username = _struct.username;
bot = _struct.bot;
userId = _struct.userId;
discriminator = _struct.discriminator;
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Users_GetCurrentUserPremiumType

**Discord Function:** [GetCurrentUserPremiumType](https://discord.com/developers/docs/developer-tools/game-sdk#getcurrentuserpremiumtype)

This function gets the [Discord_PremiumType](users#discord_premiumtype) for the currently connected user.

<br>

**Syntax:**

> ```gml
> Discord_Users_GetCurrentUserPremiumType()
> ```

<br>

 <br>

<br>

**Returns:**

> [Discord_PremiumType](users#discord_premiumtype)

<br>

**Example:**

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

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Users_GetUser

**Discord Function:** [GetUser](https://discord.com/developers/docs/developer-tools/game-sdk#getuser)

This function gets user information for a given ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Users_GetUser(userId)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Identifier of the user|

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
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The result code of the async request|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_User_GetUser"`|
|user|[User](users#user)|The user data|

<br>

**Example:**

```gml
Discord_Users_GetUser(userId);
```

The code sample above saves the identifier that can be used inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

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

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Users_SetCurrentUsername

**Discord Function:** N/A

This function sets the current user's username information.

<br>

**Syntax:**

> ```gml
> Discord_Users_SetCurrentUsername(username)
> ```

|Argument|Type|Description|
|----|----|----|
|username|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new username to be applied to the current user.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
Discord_User_SetCurrentUsername("SuperUser");
```
The code sample above will update the current user's username.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_UserStatus

**Discord Enum:** [Status Enum](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#status-enum)

The Status enum represents the online status of a user on Discord.

These constants are referenced by the following structs:

* [Presence](users#presence)

<br>

|Member|Description|
|----|----|
|`Discord_UserStatus_Offline`|0 The user is offline.|
|`Discord_UserStatus_Online`|1 The user is online.|
|`Discord_UserStatus_Idle`|2 The user is idle (i.e., away from keyboard or has been inactive for a certain amount of time).|
|`Discord_UserStatus_DoNotDisturb`|3 The user is in "do not disturb" mode, indicating that they do not want to be disturbed or receive notifications.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_PremiumType

**Discord Enum:** [PremiumType Enum](https://discord.com/developers/docs/developer-tools/game-sdk#premiumtype-enum)

The PremiumType enum describes the type of Nitro subscription a user has. It has the following values and descriptions:

These constants are referenced by the following functions:

* [Discord_Users_GetCurrentUserPremiumType](users#discord_users_getcurrentuserpremiumtype)

<br>

|Member|Description|
|----|----|
|`Discord_PremiumType_None`|0 Not a Nitro subscriber|
|`Discord_PremiumType_Tier1`|1 Nitro Classic subscriber|
|`Discord_PremiumType_Tier2`|2 Nitro subscriber|
|`Discord_PremiumType_Tier3`|3 Nitro Basic subscriber (formerly Nitro)|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# User

**Discord Struct:** [User Structure](https://discord.com/developers/docs/developer-tools/game-sdk#user-struct)

This struct stores information about a Discord user.

This struct is referenced by the following functions:

* [Discord_Users_GetCurrentUser](users#discord_users_getcurrentuser)
* [Discord_Users_GetUser](users#discord_users_getuser)

This struct is referenced by the following structs:

* [Relationship](relationships#relationship)

<br>

|Member|Type|Description|
|----|----|----|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique ID assigned to the user by Discord.|
|username|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The username of the user, which is the name displayed on their profile and in chat messages.|
|discriminator|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The four-digit number that appears after the username, used to distinguish between users with the same username.|
|avatar|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The hash of the user's avatar image.|
|bot|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A boolean value indicating whether the user is a bot account or a human user.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Presence

**Discord Struct:** [Presence Struct](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#presence-struct)

The Presence struct contains information about a user's current online status and activity.

This struct is referenced by the following structs:

* [Relationship](relationships#relationship)

<br>

|Member|Type|Description|
|----|----|----|
|Status|[Discord_UserStatus](users#discord_userstatus)|The user's current online status.|
|Activity|[Activity](activities#activity)|The user's current activity, if any.|

<br>