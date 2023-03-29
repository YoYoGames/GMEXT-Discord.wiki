<a id="top"></a>

# Images

## Functions

* [`Discord_Images_Fetch`](#discord_images_fetch)

## Async Event Types

* [`Discord_Images_Fetch`](#discord_images_fetch-1)

<br />
<br />

# Functions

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

> [Async Social Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) of type [`Discord_Images_Fetch`](#discord_images_fetch-1)

### Example

```gml
// Create Event /////////////////////////////////////////////

Discord_Images_Fetch(userId, 64);


// Async Event /////////////////////////////////////////////

if(async_load[?"result"] == Discord_OK)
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

<br />
<br />

# Async Event Types

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Images_Fetch

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Images_Fetch"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the user whose avatar you requested.|
|width|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the avatar image|
|height|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the avatar image|
|buffer|[Buffer ID](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|A buffer containing the avatar image data.|

<br />
