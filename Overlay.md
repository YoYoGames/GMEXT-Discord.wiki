<a id="top"></a>

# Overlay

## Functions

* [`Discord_Overlay_OpenActivityInvite`](#discord_overlay_openactivityinvite)
* [`Discord_Overlay_IsEnabled`](#discord_overlay_isenabled)
* [`Discord_Overlay_IsLocked`](#discord_overlay_islocked)
* [`Discord_Overlay_OpenGuildInvite`](#discord_overlay_openguildinvite)
* [`Discord_Overlay_OpenVoiceSettings`](#discord_overlay_openvoicesettings)
* [`Discord_Overlay_SetLocked`](#discord_overlay_setlocked)

## Async Event Types

* [`Discord_Overlay_OpenGuildInvite`](#discord_overlay_openguildinvite-1)
* [`Discord_Overlay_SetLocked`](#discord_overlay_setlocked-1)
* [`Discord_Overlay_OpenVoiceSettings`](#discord_overlay_openvoicesettings-1)

# Functions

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
|value|[Discord_ActivityActionType](Activities#discord_activityactiontype)|What type of invite to send|

### Returns

> N/A

### Example

```gml
Discord_Overlay_OpenActivityInvite(Discord_ActivityActionType_Spectate);
```

The code sample above triggers an activity invite overlay that can be listened for inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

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

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Overlay_OpenGuildInvite`](#discord_overlay_openguildinvite-1)

### Example

```gml
identifier = Discord_Overlay_OpenGuildInvite();
```

The code sample above save the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "Discord_Overlay_OpenGuildInvite")
if(async_load[? "identifier"] == identifier)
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

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Overlay_OpenVoiceSettings`](#discord_overlay_openvoicesettings-1)

### Example

```gml
identifier = Discord_Overlay_OpenVoiceSettings();
```

The code sample above saves the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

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

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_SetLocked

Locks or unlocks input in the overlay. Calling `Discord_Overlay_SetLocked(true)` will also close any modals in the overlay or in-app from things like IAP purchase flows and disallow input.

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

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Overlay_SetLocked`](#discord_overlay_setlocked-1)

### Example

```gml
identifier = Discord_Overlay_SetLocked();
```

The code sample above save the identifier that can be used inside an [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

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

The code above matches the response against the correct event **type** and logs the success of the task.

<br />
<br />

# Async Event Types

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenGuildInvite

|Key|Type|Description|
|---|---|---|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Overlay_OpenGuildInvite"|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_SetLocked

|Key|Type|Description|
|---|---|---|
|id|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous request ID|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Overlay_SetLocked"|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenVoiceSettings

|Key|Type|Description|
|---|---|---|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request|
|success|[boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the request was successful|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Overlay_OpenVoiceSettings"|

<br />