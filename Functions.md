<a id="top"></a>

# Core Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Core_Create

Initializes the Discord extension. If Discord is not running, it will:

  1. Close your game
  2. Open Discord
  3. Attempt to re-open your game

### Syntax

```gml
Discord_Core_Create(appId)
```

|Argument|Type|Description|
|---|---|---|
|appId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Application identifier|

### Returns

> N/A

### Example

```gml
Discord_Core_Create(appId);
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

---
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

---
# Overlay Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenActivityInvite



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Overlay_OpenActivityInvite(activityActionType)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Overlay_OpenActivityInvite(activityActionType)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_IsEnabled



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Overlay_IsEnabled()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Overlay_IsEnabled()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_IsLocked



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Overlay_IsLocked()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Overlay_IsLocked()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenGuildInvite



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Overlay_OpenGuildInvite(code)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Overlay_OpenGuildInvite(code)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenVoiceSettings



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Overlay_OpenVoiceSettings()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Overlay_OpenVoiceSettings()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_SetLocked



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Overlay_SetLocked(locked)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Overlay_SetLocked(locked)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# Relationships Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Filter



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Relationships_Filter(type)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Relationships_Filter(type)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Count



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Relationships_Count()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Relationships_Count()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Get



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Relationships_Get(userId)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Relationships_Get(userId)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_GetAt



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Relationships_GetAt(index)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Relationships_GetAt(index)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# Users Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetCurrentUser



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Users_GetCurrentUser()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Users_GetCurrentUser()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetCurrentUserPremiumType



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Users_GetCurrentUserPremiumType()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Users_GetCurrentUserPremiumType()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetUser



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Users_GetUser(userId)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Users_GetUser(userId)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_SetCurrentUsername



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Users_SetCurrentUsername(name)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Users_SetCurrentUsername(name)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
# Activities Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_UpdateActivity



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Activities_UpdateActivity(activityData)
```

|Argument|Type|Description|
|---|---|---|
|activityData|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Activities_UpdateActivity(activityData)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_AcceptInvite



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Activities_AcceptInvite(userId)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Activities_AcceptInvite(userId)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_ClearActivity



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Activities_ClearActivity()
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Activities_ClearActivity()
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendInvite



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Activities_SendInvite(userId,type,content)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Activities_SendInvite(userId,type,content)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendRequestReply



> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
Discord_Activities_SendRequestReply(userId,requestReply)
```




### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
Discord_Activities_SendRequestReply(userId,requestReply)
```

### Replaces

```gml
replaces_this_function()
```

<br />
<br />

---
