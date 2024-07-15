<a id="top"></a>

# Core

## Functions

* [`Discord_Core_Create`](#discord_core_create)
* [`Discord_Core_RunCallbacks`](#discord_core_runcallbacks)

## Constants

* [`Discord_OK`](#discord_ok)

<br />

# Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Core_Create

This function initialises the Discord extension and returns whether this was successful.

The `creationFlag` parameter determines if the Discord extension requires or doesn't require Discord to be running. If the optional `creationFlag` is set to `Discord_CreateFlags_Default` (the default value) and Discord is not running, it will:

  1. Close your game
  2. Open Discord
  3. Attempt to re-open your game

### Syntax

```gml
Discord_Core_Create(appId, creationFlag)
```

|Argument|Type|Description|
|---|---|---|
|appId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Application identifier|
|creationFlag|Discord_CreateFlags|**OPTIONAL** `Discord_CreateFlags_Default` or `Discord_CreateFlags_NoRequireDiscord`|

### Returns

> [bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

### Example

```gml
if(!Discord_Core_Create(_applicationId, Discord_CreateFlags_Default))
{
    show_message_async("Discord Initialization Error");
    exit;
}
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

# Constants

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_OK

|Constant|Value|Description|
|---|---|---|
|Discord_OK|0|A constant that indicates that the result is OK.|

## Discord_CreateFlags

**Discord Enum:** [CreateFlags Enum](https://discord.com/developers/docs/game-sdk/discord#data-models-createflags-enum)

|Constant|Value|Description|
|---|---|---|
|Discord_CreateFlags_Default|0|Requires Discord to be running to play the game|
|Discord_CreateFlags_NoRequireDiscord|1|Does not require Discord to be running, use this on other platforms|

<br />
<br />