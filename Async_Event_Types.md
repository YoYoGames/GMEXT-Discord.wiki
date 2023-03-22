<a id="top"></a>

# Async Event Types

<!-- Page HTML do not touch -->
<a /><p align="right">[](#top)</p>

This page lists the different async event "types" that are returned by the extension, and the possible keys that will be present in the [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) ds_map.

<br />

---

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

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_OpenGuildInvite


<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Application_GetOAuth2Token


<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Overlay_SetLocked



<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Users_GetUser

|Key|Datatype|Description|
|---|---|---|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_User_GetUser"|
|user|[User](Structures#user)|The user data|


<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_UpdateActivity

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|


<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_AcceptInvite

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_AcceptInvite"|
|result[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_ClearActivity

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_ClearActivity"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendInvite

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_SendInvite"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|

<br />

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Activities_SendRequestReply

|Key|Datatype|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"Discord_Activities_SendRequestReply"|
|result|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Result code of the async request.|
|success|[bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current request was successful or not.|