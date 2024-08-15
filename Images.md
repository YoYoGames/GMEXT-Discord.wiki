<a id="top"></a>

# **Images**

**Discord SDK:** [Images](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Images.md)

> [!WARNING]
>
>  The Game SDK's Images functionality has been deprecated by Discord.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [Discord_Images_Fetch](images#discord_images_fetch)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Images_Fetch

**Discord Function:** [Fetch](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Images.md#fetch)

This function prepares an image to later retrieve data about it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> Discord_Images_Fetch(userId, size)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the user whose avatar you want to get.|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resolution at which you want the image (needs to be a power of 2)|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"Discord_Images_Fetch"`|
|result|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the user whose avatar you requested.|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the avatar image|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the avatar image|
|buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|A buffer containing the avatar image data.|

<br>

**Example:**

```gml
/// Create Event
Discord_Images_Fetch(userId, 64);

/// Async Event
if(async_load[?"result"] != Discord_OK)
{
    exit;
}

switch(async_load[?"type"])
{
    case "Discord_Images_Fetch":

        // If user ids don't match bail
        if (userId != async_load[?"userId"]) exit;

        var buffer = async_load[?"buffer"];

        surf = surface_create(async_load[?"width"], async_load[?"height"]);
        buffer_set_surface(buffer, surf, 0);

        buffer_delete(buffer);
        break;
}
```

<br>

<br>