## Discord_OK

|Constant|Value|Description|
|---|---|---|
|Discord_OK|0|A constant that indicates that the result is OK.|

<br />
<br />

## Discord_ActivityType

To be used with [`Discord_Activities_UpdateActivity`](Functions#discord_activities_updateactivity)

|Constant|Value|Description|
|---|---|---|
|Discord_ActivityType_Playing|0|Represents the playing activity type; useful when user is playing games.|
|Discord_ActivityType_Streaming|1|Represents the streaming activity type; useful when user is streaming on discord, twitch or other platforms.|
|Discord_ActivityType_Listening|2|Represents the listening activity type; useful when user is listening to music on spotify or other platforms.|
|Discord_ActivityType_Watching|3|Represents the watching activity type; useful when user is watching their favorite shows.|
|Discord_ActivityType_Custom|4|Represents any custom activity type|
|Discord_ActivityType_Competing|5|Represents the competing activity type|

<br />
<br />

## Discord_ActivityActionType

|Constant|Value|Description|
|---|---|---|
|Discord_ActivityActionType_Join|1|Represents the action of joining an activity.|
|Discord_ActivityActionType_Spectate|2|Represents the action of spectating an activity.|

<br />
<br />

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

## Discord_PremiumType

The PremiumType enum describes the type of Nitro subscription a user has. It has the following values and descriptions: 

|Constant|Value|Description|
|---|---|---|
|Discord_PremiumType_None|0|Not a Nitro subscriber|
|Discord_PremiumType_Tier1|1|Nitro Classic subscriber|
|Discord_PremiumType_Tier2|2|Nitro subscriber|
|Discord_PremiumType_Tier3|3|Nitro Basic subscriber (formerly Nitro)|

<br />
<br />

## Discord_ActivityJoinRequestReply

|Constant|Value|Description|
|---|---|---|
|Discord_ActivityJoinRequestReply_No|0|Do not join|
|Discord_ActivityJoinRequestReply_Yes|1|Join|
|Discord_ActivityJoinRequestReply_Ignore|2|Ignore the join request|

<br />
<br />

