<a id="top"></a>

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