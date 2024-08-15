<a id="top"></a>

# **Overlay**

**Discord SDK:** [Overlay](https://discord.com/developers/docs/developer-tools/game-sdk#overlay)

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [Discord_Overlay_OpenActivityInvite](overlay#discord_overlay_openactivityinvite)
* [Discord_Overlay_IsEnabled](overlay#discord_overlay_isenabled)
* [Discord_Overlay_IsLocked](overlay#discord_overlay_islocked)
* [Discord_Overlay_OpenGuildInvite](overlay#discord_overlay_openguildinvite)
* [Discord_Overlay_OpenVoiceSettings](overlay#discord_overlay_openvoicesettings)
* [Discord_Overlay_SetLocked](overlay#discord_overlay_setlocked)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Overlay_OpenActivityInvite

**Discord Function:** [OpenActivityInvite](https://discord.com/developers/docs/developer-tools/game-sdk#openactivityinvite)

This function opens the overlay modal for sending game invitations to users, channels, and servers. If you do not have a valid activity with all the required fields, this call will error. See [Activity Action Field Requirements](https://discord.com/developers/docs/game-sdk/activities#activity-action-field-requirements) for the fields required to have join and spectate invites function properly.

<br>

**Syntax:**

> ```gml
> Discord_Overlay_OpenActivityInvite(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Discord_ActivityActionType](activities#discord_activityactiontype)|What type of invite to send|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
Discord_Overlay_OpenActivityInvite(Discord_ActivityActionType_Spectate);
```

The code sample above triggers an activity invite overlay that can be listened for inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_OpenActivityInvite")
{
    if (async_load[? "result"] == Discord_OK)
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

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Overlay_IsEnabled

**Discord Function:** [IsEnabled](https://discord.com/developers/docs/developer-tools/game-sdk#isenabled)

This function checks whether the user has the overlay enabled or disabled. If the overlay is disabled, all the functionality in this manager will still work. The calls will instead focus the Discord client and show the modal there instead.

<br>

**Syntax:**

> ```gml
> Discord_Overlay_IsEnabled()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _overlay_is_enabled = Discord_Overlay_IsEnabled();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Overlay_IsLocked

**Discord Function:** [IsLocked](https://discord.com/developers/docs/developer-tools/game-sdk#islocked)

This function checks if the overlay is currently locked or unlocked.

<br>

**Syntax:**

> ```gml
> Discord_Overlay_IsLocked()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _overlay_is_locked = Discord_Overlay_IsLocked();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Overlay_OpenGuildInvite

**Discord Function:** [OpenGuildInvite](https://discord.com/developers/docs/developer-tools/game-sdk#openguildinvite)

This function opens the overlay modal for joining a Discord guild, given its invite code.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Overlay_OpenGuildInvite(code)
> ```

|Argument|Type|Description|
|----|----|----|
|code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The server invitation code|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Overlay_OpenGuildInvite"`|

<br>

**Example:**

```gml
identifier = Discord_Overlay_OpenGuildInvite();
```
The code above saves the identifier that can be used inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "identifier"] == identifier)
if (async_load[? "type"] == "Discord_Overlay_OpenGuildInvite")
{
    if (async_load[? "status"] == Discord_OK)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Overlay_OpenVoiceSettings

**Discord Function:** [OpenVoiceSettings](https://discord.com/developers/docs/developer-tools/game-sdk#openvoicesettings)

This function opens the overlay widget for voice settings for the currently connected application. These settings are unique to each user within the context of your application. That means that a user can have different favorite voice settings for each of their games!

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Overlay_OpenVoiceSettings()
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
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The result code of the async request|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the request was successful|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Overlay_OpenVoiceSettings"`|

<br>

**Example:**

```gml
identifier = Discord_Overlay_OpenVoiceSettings();
```

The code sample above saves the identifier that can be used inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_OpenVoiceSettings")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == Discord_OK)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Overlay_SetLocked

**Discord Function:** [SetLocked](https://discord.com/developers/docs/developer-tools/game-sdk#setlocked)

This function locks or unlocks input in the overlay. Calling `Discord_Overlay_SetLocked(true)` will also close any modals in the overlay or in-app from things like IAP purchase flows and disallow input.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Overlay_SetLocked(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to lock (`true`) or unlocked (`false`) the overlay|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous request ID|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Overlay_SetLocked"`|

<br>

**Example:**

```gml
identifier = Discord_Overlay_SetLocked();
```
The code above saves the identifier that can be used inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_SetLocked")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == Discord_OK)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```

<br>

<br>