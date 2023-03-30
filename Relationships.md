<a id="top"></a>

# Relationships

## Functions

* [`Discord_Relationships_Filter`](#discord_relationships_filter)
* [`Discord_Relationships_Count`](#discord_relationships_count)
* [`Discord_Relationships_Get`](#discord_relationships_get)
* [`Discord_Relationships_GetAt`](#discord_relationships_getat)

## Data Types

* [`Relationship`](#relationship)

## Constants

* [`Discord_RelationshipType`](#discord_relationshiptype)

# Functions

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Filter

This function performs a query over the relationships of the current user selection only the ones that match the given type.

### Syntax

```gml
Discord_Relationships_Filter(type)
```

|Argument|Type|Description|
|---|---|---|
|type|[`Discord_RelationshipType`](#discord_relationshiptype)|The type of relationship to filter when performing the query|

### Returns

> N/A

### Example

```gml
Discord_Relationship_Filter(Discord_RelationshipType_Friend);
count = Discord_Relationships_Count();
for(var a = 0 ; a < count ; a++)
{
    var struct = Discord_Relationships_GetAt(a);
    type = struct.type;
    username = struct.username;
    avatar = struct.avatar;
    id = struct.id;
    bot = struct.bot;
    discriminator = struct.discriminator;
    //Do something each loop with this information..
}
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Count

Get the number of relationships that match your previous query.

### Syntax

```gml
Discord_Relationships_Count()
```

### Returns

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)


### Example

```gml
Discord_Relationships_Filter(Discord_Relationship_Filter_Friend);
count = Discord_Relationships_Count();
for(var a = 0 ; a < count ; a++)
{
    var struct = Discord_Relationships_GetAt(a);
    type = struct.type;
    username = struct.username;
    avatar = struct.avatar;
    id = struct.id;
    bot = struct.bot;
    discriminator = struct.discriminator;
    //Do something each loop with this information..
}
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_Get

Get the relationship between the current user and a given user by id.

### Syntax

```gml
Discord_Relationships_Get(userId)
```

|Argument|Type|Description|
|---|---|---|
|userId|[int64](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|User identifier|

### Returns

> [Relationship](#relationship) struct

### Example

```gml
var struct = Discord_Relationships_getAt(userId);
type = struct.type;
username = struct.username;
avatar = struct.avatar;
userId = struct.userId;
bot = struct.bot;
discriminator = struct.discriminator;
```

<br />
<br />

---
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_Relationships_GetAt

Get the relationship at a given index when iterating over a list of relationships.

> __:warning: REQUIRES__ This function requires a previous call to the function [Discord_Relationships_Filter](#discord_relationships_filter).

### Syntax

```gml
Discord_Relationships_GetAt(index)
```

|Argument|Type|Description|
|---|---|---|
|indx|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the relationship|

### Returns

> [`Relationship`](#relationship) struct

### Example

```gml
Discord_Relationships_Filter(Discord_RelationshipType_Friend);
count = Discord_Relationship_Count()
for(var a = 0 ; a < count ; a++)
{
    var struct = Discord_Relationship_GetAt(a)
    type = struct.type
    username = struct.username
    avatar = struct.avatar
    userId = struct.id
    bot = struct.bot
    discriminator = struct.discriminator
   
    //Do something each loop with this information..
}
```

<br />
<br />

# Data Types

## Relationship

The Relationship structure returned by the following functions:

  * [`Discord_Relationships_Get`](Functions#discord-relationships-get)
  * [`Discord_Relationships_GetAt`](Functions#discord-relationships-get-at)

  contains information about the user with whom the connected user has a relationship. The structure includes the user's username, avatar, user ID, whether they are a bot or not, and their discriminator.

  The "username" field contains the username of the user, which is the name displayed on their profile and in chat messages. The "avatar" field contains the URL of the user's avatar image. The "userId" field contains the unique user ID assigned by Discord. The "bot" field is a boolean value indicating whether the user is a bot account or a human user. The "discriminator" field contains the four-digit number that appears after the username, used to distinguish between users with the same username.

  Here is a table summarizing the fields in the "relationship" structure and their meanings:

|Field|Type|Description|
|---|---|---|
|type|[Discord_RelationshipType](#discord_relationshiptype)|The username of the user, which is the name displayed on their profile and in chat messages.|
|user|[`User`](Users#user|The user the relationship is for.|
|presence|[`Presence`](Users#presence)|That user's current presence|

<br />
<br />

# Constants

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_RelationshipType

|Constant|Value|Description|
|---|---|---|
|Discord_RelationshipType_None|0|User has no intrinsic relationship on Discord.|
|Discord_RelationshipType_Friend|1|User is a friend of the connected user, and they can see each other's online status, send direct messages, etc.|
|Discord_RelationshipType_Blocked|2|User is blocked by the connected user and cannot interact with them on Discord.|
|Discord_RelationshipType_PendingIncoming|3|User has sent a friend request to the connected user, but it has not yet been accepted.|
|Discord_RelationshipType_PendingOutgoing|4|Connected user has sent a friend request to the other user, but it has not yet been accepted.|
|Discord_RelationshipType_Implicit|5|Users are not friends but interact with each other often, based on frequency and recency of interactions.|

<br />
<br />
