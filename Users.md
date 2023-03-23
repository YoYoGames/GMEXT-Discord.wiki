<a id="top"></a>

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