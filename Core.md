<a id="top"></a>

# **Core**

**Discord SDK:** [Discord](https://discord.com/developers/docs/game-sdk/discord)

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [Discord_Core_Create](core#discord_core_create)
* [Discord_Core_RunCallbacks](core#discord_core_runcallbacks)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [Discord_Result](core#discord_result)
* [Discord_CreateFlags](core#discord_createflags)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Core_Create

**Discord Function:** [Create](https://discord.com/developers/docs/developer-tools/game-sdk#create)

This function initialises the Discord extension and returns whether this was successful.
The `creationFlag` parameter determines if the Discord extension requires or doesn't require Discord to be running. If the optional `creationFlag` is set to `Discord_CreateFlags_Default` (the default value) and Discord is not running, it will:

  1. Close your game
  2. Open Discord
  3. Attempt to re-open your game

<br>

**Syntax:**

> ```gml
> Discord_Core_Create(appId, creationFlag=Discord_CreateFlags_Default)
> ```

|Argument|Type|Description|
|----|----|----|
|appId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Application identifier|
|creationFlag|[Discord_CreateFlags](core#discord_createflags)|`Discord_CreateFlags_Default` or `Discord_CreateFlags_NoRequireDiscord`|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(!Discord_Core_Create(_applicationId, Discord_CreateFlags_Default))
{
    show_message_async("Discord Initialisation Error");
    exit;
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Core_RunCallbacks

**Discord Function:** [RunCallbacks](https://discord.com/developers/docs/developer-tools/game-sdk#runcallbacks)

This function requests the extension instances to do work.

> [!WARNING]
>
>  It is imperative that this function is called at regular intervals to ensure that all the services offered by the SDK function optimally.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Core_RunCallbacks()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

This async event is triggered whenever the user struct of the currently connected user changes. They may have changed their avatar, username, or something else.

|Key|Type|Description|
|----|----|----|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"Discord_Users_OnCurrentUserUpdate"`|

<br>

**Example:**

```gml
/// Step Event
Discord_Core_RunCallbacks();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Result

**Discord Enum:** [Result Enum](https://discord.com/developers/docs/developer-tools/game-sdk#result-enum)

<br>

|Member|Description|
|----|----|
|`Discord_OK`|0 A constant that indicates that the result is OK|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_CreateFlags

**Discord Enum:** [CreateFlags Enum](https://discord.com/developers/docs/developer-tools/game-sdk#createflags-enum)

These constants are referenced by the following functions:

* [Discord_Core_Create](core#discord_core_create)

<br>

|Member|Description|
|----|----|
|`Discord_CreateFlags_Default`|0 Requires Discord to be running to play the game|
|`Discord_CreateFlags_NoRequireDiscord`|1 Does not require Discord to be running, use this on other platforms|

<br>