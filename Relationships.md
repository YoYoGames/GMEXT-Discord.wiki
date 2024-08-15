<a id="top"></a>

# **Relationships**

**Discord SDK:** [Relationships](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#relationships)

> [!WARNING]
>
>  The Game SDK's Relationships functionality has been deprecated by Discord.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [Discord_Relationships_Filter](relationships#discord_relationships_filter)
* [Discord_Relationships_Count](relationships#discord_relationships_count)
* [Discord_Relationships_Get](relationships#discord_relationships_get)
* [Discord_Relationships_GetAt](relationships#discord_relationships_getat)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [Relationship](relationships#relationship)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [Discord_RelationshipType](relationships#discord_relationshiptype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Relationships_Filter

**Discord Function:** [Filter](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#filter)

This function performs a query over the relationships of the current user selection only the ones that match the given type.

<br>

**Syntax:**

> ```gml
> Discord_Relationships_Filter(type)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[Discord_RelationshipType](relationships#discord_relationshiptype)|The type of relationship to filter when performing the query|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
Discord_Relationship_Filter(Discord_RelationshipType_Friend);
count = Discord_Relationships_Count();
for(var a = 0 ; a < count ; a++)
{
    var _struct = Discord_Relationships_GetAt(a);
    type = _struct.type;
    username = _struct.username;
    avatar = _struct.avatar;
    id = _struct.id;
    bot = _struct.bot;
    discriminator = _struct.discriminator;
    //Do something each loop with this information..
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Relationships_Count

**Discord Function:** [Count](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#count)

This function gets the number of relationships that match your previous query.

<br>

**Syntax:**

> ```gml
> Discord_Relationships_Count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
Discord_Relationships_Filter(Discord_Relationship_Filter_Friend);
count = Discord_Relationships_Count();
for(var a = 0 ; a < count ; a++)
{
    var _struct = Discord_Relationships_GetAt(a);
    type = _struct.type;
    username = _struct.username;
    avatar = _struct.avatar;
    id = _struct.id;
    bot = _struct.bot;
    discriminator = _struct.discriminator;
    //Do something each loop with this information..
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Relationships_Get

**Discord Function:** [Get](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#get)

This function gets the relationship between the current user and a given user by ID.

<br>

**Syntax:**

> ```gml
> Discord_Relationships_Get(userId)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|User identifier|

<br>

 <br>

<br>

**Returns:**

> [Relationship](relationships#relationship)

<br>

**Example:**

```gml
var _struct = Discord_Relationships_Get(userId);
type = _struct.type;
username = _struct.username;
avatar = _struct.avatar;
userId = _struct.userId;
bot = _struct.bot;
discriminator = _struct.discriminator;
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_Relationships_GetAt

**Discord Function:** [GetAt](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#getat)

This function gets the relationship at a given index when iterating over a list of relationships.

> [!WARNING]
>
>  This function requires a previous call to the function [Discord_Relationships_Filter](relationships#discord_relationships_filter).

<br>

**Syntax:**

> ```gml
> Discord_Relationships_GetAt(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the relationship|

<br>

 <br>

<br>

**Returns:**

> [Relationship](relationships#relationship)

<br>

**Example:**

```gml
Discord_Relationships_Filter(Discord_RelationshipType_Friend);
count = Discord_Relationships_Count();
for(var a = 0 ; a < count ; a++)
{
    var _struct = Discord_Relationships_GetAt(a);
    type = _struct.type;
    username = _struct.username;
    avatar = _struct.avatar;
    userId = _struct.id;
    bot = _struct.bot;
    discriminator = _struct.discriminator;

    //Do something each loop with this information..
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Discord_RelationshipType

**Discord Function:** [RelationshipType Enum](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#relationshiptype-enum)

These constants are referenced by the following functions:

* [Discord_Relationships_Filter](relationships#discord_relationships_filter)

These constants are referenced by the following structs:

* [Relationship](relationships#relationship)

<br>

|Member|Description|
|----|----|
|`Discord_RelationshipType_None`|0 User has no intrinsic relationship on Discord.|
|`Discord_RelationshipType_Friend`|1 User is a friend of the connected user, and they can see each other's online status, send direct messages, etc.|
|`Discord_RelationshipType_Blocked`|2 User is blocked by the connected user and cannot interact with them on Discord.|
|`Discord_RelationshipType_PendingIncoming`|3 User has sent a friend request to the connected user, but it has not yet been accepted.|
|`Discord_RelationshipType_PendingOutgoing`|4 Connected user has sent a friend request to the other user, but it has not yet been accepted.|
|`Discord_RelationshipType_Implicit`|5 Users are not friends but interact with each other often, based on frequency and recency of interactions.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Relationship

**Discord Struct:** [Relationship Struct](https://github.com/discord/discord-api-docs/blob/legacy-gamesdk/docs/game_sdk/Relationships.md#relationship-struct)

This struct contains information about the user with whom the connected user has a relationship. It includes the type of relationship with the user, the other user's presence and details on the other user.
The details on the other user are stored in the `user` field, which holds a struct with: the username of the user (the name displayed on their profile and in chat messages), the `avatar` field (the URL of the user's avatar image), the `userId` field (the unique user ID assigned by Discord), the `bot` field (a boolean value indicating whether the user is a bot account or a human user) and the `discriminator` field (contains the four-digit number that appears after the username, used to distinguish between users with the same username).

Here is a table summarizing the fields in the "relationship" structure and their meanings:

This struct is referenced by the following functions:

* [Discord_Relationships_Get](relationships#discord_relationships_get)
* [Discord_Relationships_GetAt](relationships#discord_relationships_getat)

<br>

|Member|Type|Description|
|----|----|----|
|type|[Discord_RelationshipType](relationships#discord_relationshiptype)|The username of the user, which is the name displayed on their profile and in chat messages.|
|user|[User](users#user)|The user the relationship is for.|
|presence|[Presence](users#presence)|That user's current presence|

<br>