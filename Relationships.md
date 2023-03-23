<a id="top"></a>

# Relationships Functions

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
|type|[Discord_RelationshipType](Constants#discord_relationshiptype)|The type of relationship to filter when performing the query|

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

> [Relationship](Structures#relationship) struct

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

> __:warning: REQUIRES__ This function requires a previous call the function [Discord_Relationships_Filter](#discord_relationships_filter).

### Syntax

```gml
Discord_Relationships_GetAt(index)
```

|Argument|Type|Description|
|---|---|---|
|indx|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the relationship|

### Returns

> [Relationship](Structures#relationship) struct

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

---