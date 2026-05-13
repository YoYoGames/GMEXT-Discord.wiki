<a id="top"></a>

# **General**

**Discord Class**: N / A

This is the General module.

## Functions

These are the functions in the General module:

* [discord_social_init](general#discord_social_init)
* [discord_social_shutdown](general#discord_social_shutdown)
* [discord_social_run_callbacks](general#discord_social_run_callbacks)

## Structs

These are the structs used by the Discord Social extension:

* [DiscordActivityInvite](general#discordactivityinvite)
* [DiscordAudioDevice](general#discordaudiodevice)
* [DiscordGuildMinimal](general#discordguildminimal)
* [DiscordLinkedLobby](general#discordlinkedlobby)
* [DiscordClientResult](general#discordclientresult)
* [DiscordUserHandle](general#discorduserhandle)
* [DiscordUserApplicationProfileHandle](general#discorduserapplicationprofilehandle)
* [DiscordChannelHandle](general#discordchannelhandle)
* [DiscordAdditionalContent](general#discordadditionalcontent)
* [DiscordLinkedChannel](general#discordlinkedchannel)
* [DiscordCallInfoHandle](general#discordcallinfohandle)
* [DiscordVoiceStateHandle](general#discordvoicestatehandle)
* [DiscordActivityParty](general#discordactivityparty)
* [DiscordActivitySecrets](general#discordactivitysecrets)
* [DiscordActivityAssets](general#discordactivityassets)
* [DiscordActivityTimestamps](general#discordactivitytimestamps)
* [DiscordActivityButton](general#discordactivitybutton)
* [DiscordGuildChannel](general#discordguildchannel)
* [DiscordRelationshipHandle](general#discordrelationshiphandle)
* [DiscordRelationshipSnapshot](general#discordrelationshipsnapshot)
* [DiscordLobbyMemberHandle](general#discordlobbymemberhandle)
* [DiscordCall](general#discordcall)
* [DiscordCallVoiceStateEntry](general#discordcallvoicestateentry)
* [DiscordActivity](general#discordactivity)
* [DiscordLobbyHandle](general#discordlobbyhandle)
* [DiscordMessageHandle](general#discordmessagehandle)
* [DiscordUserMessageSummary](general#discordusermessagesummary)
* [DiscordVADThresholdSettings](general#discordvadthresholdsettings)
* [DiscordClientCreateOptions](general#discordclientcreateoptions)
* [DiscordAuthorizationArgs](general#discordauthorizationargs)

## Constants

These are the constants used by the Discord Social extension:

* [DiscordCallError](general#discordcallerror)
* [DiscordCallStatus](general#discordcallstatus)
* [DiscordAvatarType](general#discordavatartype)
* [DiscordAdditionalContentType](general#discordadditionalcontenttype)
* [DiscordErrorType](general#discorderrortype)
* [DiscordChannelType](general#discordchanneltype)
* [DiscordActivityGamePlatforms](general#discordactivitygameplatforms)
* [DiscordAuthenticationExternalAuthType](general#discordauthenticationexternalauthtype)
* [DiscordStatusType](general#discordstatustype)
* [DiscordStatusDisplayTypes](general#discordstatusdisplaytypes)
* [DiscordActivityTypes](general#discordactivitytypes)
* [DiscordRelationshipType](general#discordrelationshiptype)
* [DiscordRelationshipGroupType](general#discordrelationshipgrouptype)
* [DiscordDisclosureTypes](general#discorddisclosuretypes)
* [DiscordActivityPartyPrivacy](general#discordactivitypartyprivacy)
* [DiscordClientThread](general#discordclientthread)
* [DiscordClientStatus](general#discordclientstatus)
* [ActivityActionTypes](general#activityactiontypes)
* [DiscordLoggingSeverity](general#discordloggingseverity)
* [DiscordClientError](general#discordclienterror)
* [DiscordAuthorizationTokenType](general#discordauthorizationtokentype)
* [DiscordAudioModeType](general#discordaudiomodetype)
* [DiscordAudioSystem](general#discordaudiosystem)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# discord_social_run_callbacks

**Discord Function**: [discordpp::RunCallbacks()](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#ab5dd8cf274f581ee1885de5816be3c29)

This function runs pending callbacks from the Discord SDK.

You should call this function periodically to process callbacks, e.g. once per frame.

<br>

**Syntax:**

> ```gml
> discord_social_run_callbacks()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# discord_social_init

**Discord Function**: N / A

This function initialises the Discord Social extension.

<br>

**Syntax:**

> ```gml
> discord_social_init(options=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[DiscordClientCreateOptions](general#discordclientcreateoptions)|The options to pass to the Discord client instance being created.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# discord_social_shutdown

**Discord Function**: N / A

This function shuts down the Discord Social extension.

<br>

**Syntax:**

> ```gml
> discord_social_shutdown()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordCallError

**Discord Enum**: [discordpp::Call::Error](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Call.html#a92b477828e777e1cab576821a170dff0)

This enum represents any network errors with the Call.

These constants are referenced by the following functions:

* [discord_social_call_set_status_changed_callback](call#discord_social_call_set_status_changed_callback)

<br>

|Member|Description|
|----|----|
|`None`|None.|
|`SignalingConnectionFailed`|SignalingConnectionFailed.|
|`SignalingUnexpectedClose`|SignalingUnexpectedClose.|
|`VoiceConnectionFailed`|VoiceConnectionFailed.|
|`JoinTimeout`|JoinTimeout.|
|`Forbidden`|Forbidden.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordCallStatus

**Discord Enum**: [discordpp::Call::Status](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Call.html#a9a8311653be2263ad61243749ff44d4e)

This enum respresents the state of the Call's network connection.

These constants are referenced by the following functions:

* [discord_social_call_set_status_changed_callback](call#discord_social_call_set_status_changed_callback)

These constants are referenced by the following structs:

* [DiscordCall](general#discordcall)

<br>

|Member|Description|
|----|----|
|`Disconnected`|Disconnected.|
|`Joining`|Joining.|
|`Connecting`|Connecting.|
|`SignalingConnected`|SignalingConnected.|
|`Connected`|Connected.|
|`Reconnecting`|Reconnecting.|
|`Disconnecting`|Disconnecting.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAvatarType

**Discord Enum**: [discordpp::UserHandle::AvatarType](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1UserHandle.html#a9cbf5933bc6181eb1900574f6eda9b18)

This enum represents the desired type of avatar URL to generate for a User.

These constants are referenced by the following structs:

* [DiscordUserHandle](general#discorduserhandle)

<br>

|Member|Description|
|----|----|
|`Gif`|Gif.|
|`Webp`|Webp.|
|`Png`|Png.|
|`Jpeg`|Jpeg.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAdditionalContentType

**Discord Enum**: [discordpp::AdditionalContentType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#aee4b786af6ac9cd4ade73eb2f873177b)

This enum represents the type of additional content contained in a message.

These constants are referenced by the following structs:

* [DiscordAdditionalContent](general#discordadditionalcontent)

<br>

|Member|Description|
|----|----|
|`Other`|Other.|
|`Attachment`|Attachment.|
|`Poll`|Poll.|
|`VoiceMessage`|VoiceMessage.|
|`Thread`|Thread.|
|`Embed`|Embed.|
|`Sticker`|Sticker.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordErrorType

**Discord Enum**: [discordpp::ErrorType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#ae19a5aed498bc40359e4d89d14ffb446)

This enum represents the various types of errors the SDK returns.

These constants are referenced by the following structs:

* [DiscordClientResult](general#discordclientresult)

<br>

|Member|Description|
|----|----|
|`None`|No error, the operation was successful.|
|`NetworkError`|The user is offline or there was some network issue that prevented an underlying HTTP call from succeeding.|
|`HTTPError`|An HTTP call was made to Discord's servers but a non success HTTP status code was returned. In some cases this may be retryable, and if so ClientResult::Retryable will be true. In most cases though the failure is due to a validation or permissions error, and the request is not retryable. ClientResult::Error and ClientResult::ErrorCode will have more information.|
|`ClientNotReady`|An operation such as sending a friend request or joining a lobby was attempted but the Client is not yet ready. Wait for Client::Status to change to Client::Status::Ready before trying again. Also be sure to call Client::Connect to begin the process of connecting to Discord's servers, otherwise the Client will never become ready.|
|`Disabled`|An operation was temporarily disabled for stability reasons.|
|`ClientDestroyed`|The Client has been destroyed and so this operation cannot complete.|
|`ValidationError`|Used when an SDK method is called but the inputs don't pass local validation. For example if one attempts to accept a friend request when there is no pending friend request for that user, this ErrorType would be used. The specific validation error will be included in the error field, and no other ClientResult fields will be set.|
|`Aborted`|The user or developer aborted an operation, such as an authorization flow.|
|`AuthorizationFailed`|An authorization function failed, but not necessarily as the result of an HTTP call that returned an error.|
|`RPCError`|An RPC call was made to Discord's desktop application, but it returned a non-success result. The error and errorCode fields should both be set with more information.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordChannelType

**Discord Enum**: [discordpp::ChannelType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a1b68b260e8659da9a7792b2b2046fe58)

This enum represents the various channel types on Discord.

For more information see:

> https://discord.com/developers/docs/resources/channel

These constants are referenced by the following structs:

* [DiscordGuildChannel](general#discordguildchannel)

<br>

|Member|Description|
|----|----|
|`GuildText`|GuildText.|
|`Dm`|Dm.|
|`GuildVoice`|GuildVoice.|
|`GroupDm`|GroupDm.|
|`GuildCategory`|GuildCategory.|
|`GuildNews`|GuildNews.|
|`GuildStore`|GuildStore.|
|`GuildNewsThread`|GuildNewsThread.|
|`GuildPublicThread`|GuildPublicThread.|
|`GuildPrivateThread`|GuildPrivateThread.|
|`GuildStageVoice`|GuildStageVoice.|
|`GuildDirectory`|GuildDirectory.|
|`GuildForum`|GuildForum.|
|`GuildMedia`|GuildMedia.|
|`Lobby`|Lobby.|
|`EphemeralDm`|EphemeralDm.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordStatusDisplayTypes

**Discord Enum**: [discordpp::StatusDisplayTypes](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a9a99c608f6825577fbcd89ded0378e25)

This enum lists which Discord RichPresence field is displayed in the user's status.

These constants are referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Description|
|----|----|
|`Name`|Name.|
|`State`|State.|
|`Details`|Details.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityGamePlatforms

**Discord Enum**: [discordpp::ActivityGamePlatforms](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a591ad54a3029d15c9c58d6064770fe87)

This enum represents the type of platforms that an activity invite can be accepted on.

These constants are referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Description|
|----|----|
|`Desktop`|Desktop.|
|`Xbox`|Xbox.|
|`Samsung`|Samsung.|
|`IOS`|IOS.|
|`Android`|Android.|
|`Embedded`|Embedded.|
|`PS4`|PS4.|
|`PS5`|PS5.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAuthenticationExternalAuthType

**Discord Docs**: [External Auth Types](https://discord.com/developers/docs/social-sdk/authentication.html#autotoc_md53)

This enumeration lists the possible external auth types.

These constants are referenced by the following functions:

* [discord_social_client_get_provisional_token](client#discord_social_client_get_provisional_token)
* [discord_social_client_get_token_from_device_provisional_merge](client#discord_social_client_get_token_from_device_provisional_merge)
* [discord_social_client_get_token_from_provisional_merge](client#discord_social_client_get_token_from_provisional_merge)
* [discord_social_client_unmerge_into_provisional_account](client#discord_social_client_unmerge_into_provisional_account)

<br>

|Member|Description|
|----|----|
|`OIDC`|OpenID Connect ID token.|
|`EpicOnlineServicesAccessToken`|Access token for Epic Online Services. Supports EOS Auth access tokens.|
|`EpicOnlineServicesIdToken`|ID token for Epic Online Services. Supports both EOS Auth + Connect ID tokens.|
|`SteamSessionTicket`|A Steam auth ticket for web generated with `discord` as the `identity`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordStatusType

**Discord Enum**: [discordpp::StatusType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a7e874dde2b41420ed5d26d4bc3ea5b43)

This enum specifies the various online statuses for a user.

These constants are referenced by the following structs:

* [DiscordUserHandle](general#discorduserhandle)

<br>

|Member|Description|
|----|----|
|`Online`|The user is online and recently active.|
|`Offline`|The user is offline and not connected to Discord.|
|`Blocked`|Blocked.|
|`Idle`|The user is online, but has not been active for a while and may be away from their computer.|
|`Dnd`|The user is online, but wishes to suppress notifications for the time being.|
|`Invisible`|The user is online, but wishes to appear as if they are offline to other users.|
|`Streaming`|The user is online and is actively streaming content.|
|`Unknown`|Unknown.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityTypes

**Discord Enum**: [discordpp::ActivityTypes](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a6c76a8cbbc9270f025fd6854d5558660)

This enumeration holds the possible types of activities that a user can be doing.

These constants are referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Description|
|----|----|
|`Playing`|Playing.|
|`Streaming`|Streaming.|
|`Listening`|Listening.|
|`Watching`|Watching.|
|`CustomStatus`|CustomStatus.|
|`Competing`|Competing.|
|`HangStatus`|HangStatus.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordRelationshipType

**Discord Enum**: [discordpp::RelationshipType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a28fc5199b9211c24124c06f30c1d0cbb)

This enum represents the possible types of relationships that can exist between two users.

These constants are referenced by the following structs:

* [DiscordRelationshipSnapshot](general#discordrelationshipsnapshot)
* [DiscordRelationshipHandle](general#discordrelationshiphandle)

<br>

|Member|Description|
|----|----|
|`None`|The user has no relationship with the other user.|
|`Friend`|The user is friends with the other user.|
|`Blocked`|The current user has blocked the target user, and so certain actions such as sending messages between these users will not work.|
|`PendingIncoming`|The current user has received a friend request from the target user, but it is not yet accepted.|
|`PendingOutgoing`|The current user has sent a friend request to the target user, but it is not yet accepted.|
|`Implicit`|The Implicit type is documented for visibility, but should be unused in the SDK.|
|`Suggestion`|The Suggestion type is documented for visibility, but should be unused in the SDK.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordRelationshipGroupType

**Discord Enum**: [discordpp::RelationshipGroupType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a503ed2f7b0bfbd435321a0e8b1dfba35)

Enum that represents the logical groups of relationships based on online status and game activity.

These constants are referenced by the following functions:

* [discord_social_client_get_relationships_by_group](client#discord_social_client_get_relationships_by_group)

<br>

|Member|Description|
|----|----|
|`OnlinePlayingGame`|Users who are online and currently playing the game.|
|`OnlineElsewhere`|Users who are online but not playing the game.|
|`Offline`|Users who are offline.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordDisclosureTypes

**Discord Enum**: [discordpp::DisclosureTypes](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a0d3a4099faa1d5870eb8a49828e05d34)

This enum represents various informational disclosures that Discord may make to users, so that the game can identity them and customize their rendering as desired.

See [MessageHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1MessageHandle.html) for more details.

These constants are referenced by the following structs:

* [DiscordMessageHandle](general#discordmessagehandle)

<br>

|Member|Description|
|----|----|
|`MessageDataVisibleOnDiscord`|This disclosure type happens the first time a user sends a message in game, and that message will be able to be viewed on Discord, so the user knows their content is being copied out of the game.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityPartyPrivacy

**Discord Enum**: [discordpp::ActivityPartyPrivacy](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a05688bf2282548dba7cca3fd26f8dbd4)

Allows your game to control the privacy of the party the user is in.

These constants are referenced by the following structs:

* [DiscordActivityParty](general#discordactivityparty)

<br>

|Member|Description|
|----|----|
|`Private`|The party is private (or unknown), which means that the user is in a party but it is not joinable without sending a request to join the party. This is the default value. You will also receive this value when receiving other users' activities as the party privacy for other users is not exposed.|
|`Public`|The party is public, which means that the user is in a party which *could* be joinable by either friends or mutual voice participants without sending a request to join the party. This depends on a user's desired Discord account privacy settings.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordClientThread

**Discord Enumeration**: [discordpp::Client::Thread](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Client.html#adadf74b4796b37cf738bdaa61993f0ba)

This enum represents the type of thread to control thread priority on.

These constants are referenced by the following functions:

* [discord_social_client_set_thread_priority](client#discord_social_client_set_thread_priority)
* [discord_social_client_thread_to_string](client#discord_social_client_thread_to_string)

<br>

|Member|Description|
|----|----|
|`Client`|Client.|
|`Voice`|Voice.|
|`Network`|Network.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordClientStatus

**Discord Enumeration**: [discordpp::Client::Status](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Client.html#a6f714c5d6aebefa91c1ff8ba97bcce22)

This enum refers to the status of the internal websocket the SDK uses to communicate with Discord.

These constants are referenced by the following functions:

* [discord_social_client_get_status](client#discord_social_client_get_status)
* [discord_social_client_set_status_changed_callback](client#discord_social_client_set_status_changed_callback)
* [discord_social_client_set_online_status](client#discord_social_client_set_online_status)
* [discord_social_client_status_to_string](client#discord_social_client_status_to_string)

<br>

|Member|Description|
|----|----|
|`Disconnected`|Disconnected.|
|`Connecting`|Connecting.|
|`Connected`|Connected.|
|`Ready`|Ready.|
|`Reconnecting`|Reconnecting.|
|`Disconnecting`|Disconnecting.|
|`HttpWait`|HttpWait.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# ActivityActionTypes

**Discord Enumeration**: [discordpp::ActivityActionTypes](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#afff4c537aa07d869a4576c87a28f36b8)

These constants are referenced by the following structs:

* [DiscordActivityInvite](general#discordactivityinvite)

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid.|
|`Join`|Join.|
|`JoinRequest`|JoinRequest.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordLoggingSeverity

**Discord Enumeration**: [discordpp::LoggingSeverity](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a4b50332ce64ddd00391c442b60c99a35)

These constants are referenced by the following functions:

* [discord_social_client_add_log_callback](client#discord_social_client_add_log_callback)
* [discord_social_client_add_voice_log_callback](client#discord_social_client_add_voice_log_callback)
* [discord_social_client_set_log_dir](client#discord_social_client_set_log_dir)
* [discord_social_client_set_voice_log_dir](client#discord_social_client_set_voice_log_dir)

<br>

|Member|Description|
|----|----|
|`Verbose`|Verbose.|
|`Info`|Info.|
|`Warning`|Warning.|
|`Error`|Error.|
|`None`|None.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordClientError

**Discord Enumeration**: [discordpp::Client::Error](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Client.html#ac8d8140b9e1251e59e59a267f8a6295f)

These constants are referenced by the following functions:

* [discord_social_client_set_status_changed_callback](client#discord_social_client_set_status_changed_callback)
* [discord_social_client_error_to_string](client#discord_social_client_error_to_string)

<br>

|Member|Description|
|----|----|
|`None`|None.|
|`ConnectionFailed`|ConnectionFailed.|
|`UnexpectedClose`|UnexpectedClose.|
|`ConnectionCanceled`|ConnectionCanceled.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAuthorizationTokenType

**Discord Enumeration**: [discordpp::AuthorizationTokenType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a1968a8b2eabcbe41a254cc88ab330a89)

This enumeration represents the type of auth token used by the SDK, either the normal tokens produced by the Discord desktop app, or an OAuth2 bearer token. Only the latter can be used by the SDK.

These constants are referenced by the following functions:

* [discord_social_client_get_provisional_token](client#discord_social_client_get_provisional_token)
* [discord_social_client_get_token](client#discord_social_client_get_token)
* [discord_social_client_get_token_from_device](client#discord_social_client_get_token_from_device)
* [discord_social_client_get_token_from_device_provisional_merge](client#discord_social_client_get_token_from_device_provisional_merge)
* [discord_social_client_get_token_from_provisional_merge](client#discord_social_client_get_token_from_provisional_merge)
* [discord_social_client_refresh_token](client#discord_social_client_refresh_token)
* [discord_social_client_update_token](client#discord_social_client_update_token)

<br>

|Member|Description|
|----|----|
|`User`|User.|
|`Bearer`|Bearer.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAudioModeType

**Discord Enumeration**: [discordpp::AudioModeType](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#ad12f4e0df799c97f417320ef861fcffb)

This enum represents whether a voice call is using push to talk or auto voice detection.

These constants are referenced by the following functions:

* [discord_social_call_set_audio_mode](call#discord_social_call_set_audio_mode)

These constants are referenced by the following structs:

* [DiscordCall](general#discordcall)

<br>

|Member|Description|
|----|----|
|`ModeUninit`|MODE_UNINIT.|
|`ModeVAD`|MODE_VAD.|
|`ModePTT`|MODE_PTT.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAudioSystem

**Discord Docs**: [discordpp::AudioSystem](https://discord.com/developers/docs/social-sdk/namespacediscordpp.html#a566c99cfc3b8ee94ca322d35bc008633)

The Discord Voice audio system to use.

These constants are referenced by the following structs:

* [DiscordClientCreateOptions](general#discordclientcreateoptions)

<br>

|Member|Description|
|----|----|
|`Standard`|Use the standard audio system.|
|`Game`|Use the game audio system.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityInvite

**Discord Class**: [discordpp::ActivityInvite](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ActivityInvite.html)

When one user invites another to join their game on Discord, it will send a message to that user. The SDK will parse those messages for you automatically, and this struct contains all of the relevant invite information which is needed to later accept that invite.

This struct is referenced by the following functions:

* [discord_social_client_accept_activity_invite](client#discord_social_client_accept_activity_invite)
* [discord_social_client_send_activity_join_request_reply](client#discord_social_client_send_activity_join_request_reply)
* [discord_social_client_set_activity_invite_created_callback](client#discord_social_client_set_activity_invite_created_callback)
* [discord_social_client_set_activity_invite_updated_callback](client#discord_social_client_set_activity_invite_updated_callback)

<br>

|Member|Type|Description|
|----|----|----|
|type|[ActivityActionTypes](general#activityactiontypes)|The type of invite that was sent.|
|sender_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID of the user who sent the invite.|
|application_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The target application of the invite.|
|parent_application_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The application ID of the parent - this is only applicable if there is a parent for a publisher's suite of applications.|
|channel_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the Discord channel in which the invite was sent.|
|message_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the Discord message that contains the invite.|
|is_valid|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this invite is currently joinable. An invite becomes invalid if it was sent more than 6 hours ago or if the sender is no longer playing the game the invite is for.|
|party_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the party the invite was sent for.|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session ID of the user who sent the invite.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAudioDevice

**Discord Class**: [discordpp::AudioDevice](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1AudioDevice.html)

This struct represents a single input or output audio device available to the user.

This struct is referenced by the following functions:

* [discord_social_client_get_current_input_device](client#discord_social_client_get_current_input_device)
* [discord_social_client_get_current_output_device](client#discord_social_client_get_current_output_device)
* [discord_social_client_get_input_devices](client#discord_social_client_get_input_devices)
* [discord_social_client_get_output_devices](client#discord_social_client_get_output_devices)
* [discord_social_client_set_device_change_callback](client#discord_social_client_set_device_change_callback)

<br>

|Member|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the audio device.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name of the audio device.|
|is_default|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the audio device is the system default device.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordRelationshipSnapshot

**Discord Class**: N / A

A RelationshipHandle represents the relationship between the current user and a target user on Discord. Relationships include friends, blocked users, and friend invites.

This struct is referenced by the following structs:

* [DiscordUserHandle](general#discorduserhandle)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the target user in this relationship.|
|discord_relationship_type|[DiscordRelationshipType](general#discordrelationshiptype)|The type of the Discord relationship.|
|game_relationship_type|[DiscordRelationshipType](general#discordrelationshiptype)|The type of the Game relationship.|
|is_spam_request|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this relationship is a spam request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordGuildMinimal

**Discord Class**: [discordpp::GuildMinimal](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1GuildMinimal.html)

This struct represents a guild (also known as a Discord server), that the current user is a member of, that contains channels that can be linked to a lobby.

This struct is referenced by the following functions:

* [discord_social_client_get_user_guilds](client#discord_social_client_get_user_guilds)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the guild.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the guild.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordLinkedLobby

**Discord Struct**: [discordpp::LinkedLobby](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1LinkedLobby.html)

This struct stores information about the lobby linked to a channel.

This struct is referenced by the following structs:

* [DiscordGuildChannel](general#discordguildchannel)

<br>

|Member|Type|Description|
|----|----|----|
|application_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the application that owns the lobby.|
|lobby_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordClientResult

**Discord Struct**: [discordpp::ClientResult](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ClientResult.html)

This struct stores information about the result of an SDK function call.

This struct is referenced by the following functions:

* [discord_social_client_set_input_device](client#discord_social_client_set_input_device)
* [discord_social_client_set_output_device](client#discord_social_client_set_output_device)
* [discord_social_client_authorize](client#discord_social_client_authorize)
* [discord_social_client_get_provisional_token](client#discord_social_client_get_provisional_token)
* [discord_social_client_get_token](client#discord_social_client_get_token)
* [discord_social_client_get_token_from_device](client#discord_social_client_get_token_from_device)
* [discord_social_client_get_token_from_device_provisional_merge](client#discord_social_client_get_token_from_device_provisional_merge)
* [discord_social_client_get_token_from_provisional_merge](client#discord_social_client_get_token_from_provisional_merge)
* [discord_social_client_refresh_token](client#discord_social_client_refresh_token)
* [discord_social_client_update_provisional_account_display_name](client#discord_social_client_update_provisional_account_display_name)
* [discord_social_client_update_token](client#discord_social_client_update_token)
* [discord_social_client_delete_user_message](client#discord_social_client_delete_user_message)
* [discord_social_client_open_message_in_discord](client#discord_social_client_open_message_in_discord)
* [discord_social_client_send_lobby_message](client#discord_social_client_send_lobby_message)
* [discord_social_client_send_lobby_message_with_metadata](client#discord_social_client_send_lobby_message_with_metadata)
* [discord_social_client_send_user_message](client#discord_social_client_send_user_message)
* [discord_social_client_send_user_message_with_metadata](client#discord_social_client_send_user_message_with_metadata)
* [discord_social_client_create_or_join_lobby](client#discord_social_client_create_or_join_lobby)
* [discord_social_client_create_or_join_lobby_with_metadata](client#discord_social_client_create_or_join_lobby_with_metadata)
* [discord_social_client_get_guild_channels](client#discord_social_client_get_guild_channels)
* [discord_social_client_get_user_guilds](client#discord_social_client_get_user_guilds)
* [discord_social_client_leave_lobby](client#discord_social_client_leave_lobby)
* [discord_social_client_link_channel_to_lobby](client#discord_social_client_link_channel_to_lobby)
* [discord_social_client_unlink_channel_from_lobby](client#discord_social_client_unlink_channel_from_lobby)
* [discord_social_client_accept_activity_invite](client#discord_social_client_accept_activity_invite)
* [discord_social_client_send_activity_invite](client#discord_social_client_send_activity_invite)
* [discord_social_client_send_activity_join_request](client#discord_social_client_send_activity_join_request)
* [discord_social_client_send_activity_join_request_reply](client#discord_social_client_send_activity_join_request_reply)
* [discord_social_client_set_online_status](client#discord_social_client_set_online_status)
* [discord_social_client_update_rich_presence](client#discord_social_client_update_rich_presence)
* [discord_social_client_accept_discord_friend_request](client#discord_social_client_accept_discord_friend_request)
* [discord_social_client_accept_game_friend_request](client#discord_social_client_accept_game_friend_request)
* [discord_social_client_block_user](client#discord_social_client_block_user)
* [discord_social_client_cancel_discord_friend_request](client#discord_social_client_cancel_discord_friend_request)
* [discord_social_client_cancel_game_friend_request](client#discord_social_client_cancel_game_friend_request)
* [discord_social_client_reject_discord_friend_request](client#discord_social_client_reject_discord_friend_request)
* [discord_social_client_reject_game_friend_request](client#discord_social_client_reject_game_friend_request)
* [discord_social_client_remove_discord_and_game_friend](client#discord_social_client_remove_discord_and_game_friend)
* [discord_social_client_remove_game_friend](client#discord_social_client_remove_game_friend)
* [discord_social_client_send_discord_friend_request](client#discord_social_client_send_discord_friend_request)
* [discord_social_client_send_discord_friend_request_by_id](client#discord_social_client_send_discord_friend_request_by_id)
* [discord_social_client_send_game_friend_request](client#discord_social_client_send_game_friend_request)
* [discord_social_client_send_game_friend_request_by_id](client#discord_social_client_send_game_friend_request_by_id)
* [discord_social_client_unblock_user](client#discord_social_client_unblock_user)
* [discord_social_client_get_discord_client_connected_user](client#discord_social_client_get_discord_client_connected_user)
* [discord_social_client_revoke_token](client#discord_social_client_revoke_token)
* [discord_social_client_exchange_child_token](client#discord_social_client_exchange_child_token)
* [discord_social_client_unmerge_into_provisional_account](client#discord_social_client_unmerge_into_provisional_account)
* [discord_social_client_edit_user_message](client#discord_social_client_edit_user_message)
* [discord_social_client_get_lobby_messages_with_limit](client#discord_social_client_get_lobby_messages_with_limit)
* [discord_social_client_get_user_message_summaries](client#discord_social_client_get_user_message_summaries)
* [discord_social_client_get_user_messages_with_limit](client#discord_social_client_get_user_messages_with_limit)
* [discord_social_client_join_linked_lobby_guild](client#discord_social_client_join_linked_lobby_guild)
* [discord_social_client_open_connected_games_settings_in_discord](client#discord_social_client_open_connected_games_settings_in_discord)

<br>

|Member|Type|Description|
|----|----|----|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A description of the error that occurred.|
|error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A more detailed error code for this failure. Currently the only use of this is when an API request is made to Discord's backend and that fails with a specific error, that error will be included in this field.|
|successful|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Equivalent to `type == DiscordErrorType.None`.|
|retryable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicates if, although an API request failed, it is safe and recommended to retry it.|
|response_body|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The full HTTP response body, which will usually be a JSON string.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status code of the API call.|
|type|[DiscordErrorType](general#discorderrortype)|The type of error that occurred. See [DiscordErrorType](general#discorderrortype) for more information.|
|retry_after|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|When a user is being rate limited by Discord (and so `status == 429`), this field should be set and is the number of seconds to wait before trying again.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordChannelHandle

**Discord Class**: [discordpp::ChannelHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ChannelHandle.html)

All messages sent on Discord are done so in a Channel. `DiscordMessageHandle.channel_id` will contain the ID of the channel a message was sent in, and [discord_social_client_get_channel_handle](client#discord_social_client_get_channel_handle) will return an instance of this class.

This struct is referenced by the following functions:

* [discord_social_client_get_channel_handle](client#discord_social_client_get_channel_handle)

This struct is referenced by the following structs:

* [DiscordMessageHandle](general#discordmessagehandle)

<br>

|Member|Type|Description|
|----|----|----|
|channel_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the channel.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the channel.|
|type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of the channel.|
|recipients|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|For DMs and GroupDMs, the user IDs of the members of the channel. For all other channels an empty array.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAdditionalContent

**Discord Class**: [discordpp::AdditionalContent](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1AdditionalContent.html)

This struct contains information about non-text content in a message that likely cannot be rendered in game such as images, videos, embeds, polls, and more.

This struct is referenced by the following structs:

* [DiscordMessageHandle](general#discordmessagehandle)

<br>

|Member|Type|Description|
|----|----|----|
|type|[DiscordAdditionalContentType](general#discordadditionalcontenttype)|Represents the type of additional content in the message.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|When the additional content is a poll or thread, this field will contain the name of the poll or thread.|
|count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Represents the number of pieces of additional content so you could for example render "2 additional images".|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordLinkedChannel

**Discord Class**: [discordpp::LinkedChannel](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1LinkedChannel.html)

This struct stores information about the channel that a lobby is linked to.

This struct is referenced by the following structs:

* [DiscordLobbyHandle](general#discordlobbyhandle)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the linked channel.|
|guild_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the guild (aka server) that owns the linked channel.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the linked channel.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordVoiceStateHandle

**Discord Class**: [discordpp::VoiceStateHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1VoiceStateHandle.html)

This struct represents the state of a single participant in a Discord voice call.

This struct is referenced by the following functions:

* [discord_social_call_get_voice_state_handle](call#discord_social_call_get_voice_state_handle)

This struct is referenced by the following structs:

* [DiscordCallVoiceStateEntry](general#discordcallvoicestateentry)

<br>

|Member|Type|Description|
|----|----|----|
|self_deaf|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Returns `true` if the given user has deafened themselves so that no one else in the call can hear them and so that they do not hear anyone else in the call either.|
|self_mute|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Returns `true` if the given user has muted themselves so that no one else in the call can hear them.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityParty

**Discord Class**: [discordpp::ActivityParty](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ActivityParty.html)

This struct represents an activity party.

This struct is referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Type|Description|
|----|----|----|
|activity_party_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Specifies the ID of the party. "Party" is used colloquially to refer to a group of players in a shared context. This could be a lobby ID, server ID, team ID, etc.|
|current_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of people currently in the party, must be at least 1.|
|max_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of people that can be in the party, must be at least 0. When 0, the UI will not display a maximum.|
|privacy|[DiscordActivityPartyPrivacy](general#discordactivitypartyprivacy)|The privacy of the party.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivitySecrets

**Discord Class**: [discordpp::ActivitySecrets](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ActivitySecrets.html)

This struct represents an activity secret.

This struct is referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Type|Description|
|----|----|----|
|join|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A secret string that is shared with users who are accepted into the party so the game knows how to join the user to the party. For example you might specify an internal game server ID or a Discord lobby ID or secret. If specified, must be a string between 2 and 128 characters.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityAssets

**Discord Class**: [discordpp::ActivityAssets](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ActivityAssets.html)

This struct controls what your rich presence looks like in the Discord client. If you don't specify any values, the icon and name of your application will be used as defaults.

This struct is referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Type|Description|
|----|----|----|
|large_image|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The primary image identifier or URL, rendered as a large square icon on a user's rich presence.|
|large_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A tooltip string that is shown when the user hovers over the large image.|
|large_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URL that opens when the user clicks/taps the large image.|
|small_image|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The secondary image, rendered as a small circle over the `large_image`.|
|small_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A tooltip string that is shown when the user hovers over the small image.|
|small_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URL that opens when the user clicks/taps the small image.|
|invite_cover_image|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite cover image identifier or URL, rendered as a banner image on activity invites.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityButton

**Discord Class**: [discordpp::ActivityButton](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ActivityButton.html)

This struct represents a button added to an activity.

This struct is referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Type|Description|
|----|----|----|
|label|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The label of the button.|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL of the button.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivityTimestamps

**Discord Class**: [discordpp::ActivityTimestamps](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ActivityTimestamps.html)

This struct holds timestamps that represent the start and end time of an activity.

This struct is referenced by the following structs:

* [DiscordActivity](general#discordactivity)

<br>

|Member|Type|Description|
|----|----|----|
|start|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The start timestamp.|
|end|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The end timestamp.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordUserApplicationProfileHandle

**Discord Class**: [discordpp::UserApplicationProfileHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1UserApplicationProfileHandle.html)

This struct represents a profile from an external identity provider, such as Steam or Epic Online Services.

This struct is referenced by the following structs:

* [DiscordUserHandle](general#discorduserhandle)

<br>

|Member|Type|Description|
|----|----|----|
|avatar_hash|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's in-game avatar hash.|
|metadata|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Any metadata set by the developer.|
|provider_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's external identity provider ID if it exists.|
|provider_issued_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's external identity provider issued user ID.|
|provider_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of the external identity provider.|
|username|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's in-game username.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordUserMessageSummary

**Discord Class**: [discordpp::UserMessageSummary](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1UserMessageSummary.html)

This struct represents a summary of a DM conversation with a user.

This struct is referenced by the following functions:

* [discord_social_client_get_user_message_summaries](client#discord_social_client_get_user_message_summaries)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the other user in the DM conversation.|
|last_message_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the last message sent in the DM conversation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordVADThresholdSettings

**Discord Class**: [discordpp::VADThresholdSettings](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1VADThresholdSettings.html)

This struct holds settings for the void auto detection threshold for picking up activity from a user's mic.

This struct is referenced by the following functions:

* [discord_social_call_get_vad_threshold](call#discord_social_call_get_vad_threshold)

This struct is referenced by the following structs:

* [DiscordCall](general#discordcall)

<br>

|Member|Type|Description|
|----|----|----|
|automatic|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not Discord is currently automatically setting and detecting the appropriate threshold to use.|
|vad_threshold|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current void auto detection threshold value, has a range of -100, 0 and defaults to -60.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordAuthorizationArgs

**Discord Class**: [discordpp::AuthorizationArgs](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1AuthorizationArgs.html)

This struct holds arguments to the [discord_social_client_authorize](client#discord_social_client_authorize) function.

This struct is referenced by the following functions:

* [discord_social_client_authorize](client#discord_social_client_authorize)

<br>

|Member|Type|Description|
|----|----|----|
|client_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Discord application ID for your game.|
|scopes|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A space separated string of the OAuth scopes your game is requesting.|
|state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|See https://discord.com/developers/docs/topics/oauth2#state-and-security for details on this field.|
|nonce|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The nonce field is generally only useful for backend integrations using ID tokens.|
|use_code_challenge|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to use a code challenge.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordClientCreateOptions

**Discord Struct**: [discordpp::ClientCreateOptions](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1ClientCreateOptions.html)

This struct defines the options to use when creating the Discord client.

This struct is referenced by the following functions:

* [discord_social_init](general#discord_social_init)

<br>

|Member|Type|Description|
|----|----|----|
|api_base|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The base URL for the Discord API.|
|web_base|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The base URL for the Discord web application.|
|experimental_audio_system|[DiscordAudioSystem](general#discordaudiosystem)|The audio system to use. Defaults to `DiscordAudioSystem.Standard`.|
|experimental_android_prevent_comms_for_bluetooth|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to prevent communications mode on Android when Bluetooth is connected.|
|cpu_affinity_mask|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|CPU affinity mask hint for certain platforms. Depending on platform support, may or may not be ignored.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordGuildChannel

**Discord Class**: [discordpp::GuildChannel](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1GuildChannel.html)

This struct represents a channel in a guild that the current user is a member of and may be able to be linked to a lobby.

This struct is referenced by the following functions:

* [discord_social_client_get_guild_channels](client#discord_social_client_get_guild_channels)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the channel.|
|is_linkable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current user is able to link this channel to a lobby.|
|is_fully_public|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the channel is "fully public" which means every member of the guild is able to view and send messages in that channel.|
|is_viewable_and_writeable_by_all_members|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the channel is "fully public" which means every member of the guild is able to view and send messages in that channel.|
|linked_lobby|[DiscordLinkedLobby](general#discordlinkedlobby)|Information about the currently linked lobby, if any. Currently Discord enforces that a channel can only be linked to a single lobby.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the channel.|
|parent_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the parent category channel, if any.|
|position|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The position of the channel in the guild's channel list.|
|type|[DiscordChannelType](general#discordchanneltype)|The type of the channel.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordCallVoiceStateEntry

**Discord Class**: N / A

This struct holds a mapping between a user ID and the corresponding voice state handle.

This struct is referenced by the following structs:

* [DiscordCallInfoHandle](general#discordcallinfohandle)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID.|
|voice_state_handle|[DiscordVoiceStateHandle](general#discordvoicestatehandle)|The voice state handle.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordActivity

**Discord Class**: [discordpp::Activity](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Activity.html)

This struct represents one "thing" a user is doing on Discord and is part of their rich presence.

Additional information is located on the Discord Developer Portal:

* https://discord.com/developers/docs/rich-presence/overview
* https://discord.com/developers/docs/developer-tools/game-sdk#activities
* https://discord.com/developers/docs/rich-presence/best-practices

This struct is referenced by the following functions:

* [discord_social_client_update_rich_presence](client#discord_social_client_update_rich_presence)

This struct is referenced by the following structs:

* [DiscordUserHandle](general#discorduserhandle)

<br>

|Member|Type|Description|
|----|----|----|
|type|[DiscordActivityTypes](general#discordactivitytypes)|The type of activity this is.|
|details|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The state *of the what the user is doing* for this activity.|
|state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The state of *the party* for this activity.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the game or application that the activity is associated with.|
|status_display_type|[DiscordStatusDisplayTypes](general#discordstatusdisplaytypes)|Controls which field is used for the user's status message.|
|state_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URL that opens when the user clicks/taps the state text.|
|details_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URL that opens when the user clicks/taps the details text.|
|application_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The application ID of the game that the activity is associated with.|
|parent_application_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The application ID of the parent application that the activity is associated with if it exists. This is to help identify a collection of games that are from the same publisher.|
|assets|[DiscordActivityAssets](general#discordactivityassets)|Images used to customize how the Activity is displayed in the Discord client.|
|timestamps|[DiscordActivityTimestamps](general#discordactivitytimestamps)|The timestamps struct can be used to render either:|
|supported_platforms|[DiscordActivityGamePlatforms](general#discordactivitygameplatforms)|If an activity is joinable, but only on certain platforms, this field can be used to indicate which platforms the activity is joinable on. For example if a game is available on both PC and Mobile, but PC users cannot join Mobile users and vice versa, this field can be used so that an activity only shows as joinable on Discord if the user is on the appropriate platform.|
|party|[DiscordActivityParty](general#discordactivityparty)|The party struct is used to indicate the size and members of the people the current user is playing with.|
|secrets|[DiscordActivitySecrets](general#discordactivitysecrets)|The secrets struct is used in combination with the party struct to make an Activity joinable.|
|buttons|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [DiscordActivityButton](general#discordactivitybutton)|The custom buttons for the rich presence.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordCall

**Discord Class**: [discordpp::Call](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Call.html)

This struct holds information on an active voice session in a Lobby.

This struct is referenced by the following functions:

* [discord_social_client_get_call](client#discord_social_client_get_call)
* [discord_social_client_get_calls](client#discord_social_client_get_calls)
* [discord_social_client_start_call](client#discord_social_client_start_call)
* [discord_social_client_start_call_with_audio_callbacks](client#discord_social_client_start_call_with_audio_callbacks)

<br>

|Member|Type|Description|
|----|----|----|
|audio_mode|[DiscordAudioModeType](general#discordaudiomodetype)|Whether the call is configured to use voice auto detection or push to talk for the current user.|
|channel_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby with which this call is associated.|
|guild_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby with which this call is associated.|
|participants|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Holds a list of all of the user IDs of the participants in the call.|
|ptt_active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether push to talk is currently active, meaning the user is currently pressing their configured push to talk key.|
|ptt_release_delay|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Holds the time that PTT is active after the user releases the PTT key and `ptt_active` is set to `false`.|
|self_deaf|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current user is deafened.|
|self_mute|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the current user's microphone is muted.|
|vad_threshold|[DiscordVADThresholdSettings](general#discordvadthresholdsettings)|Holds the current configuration for void auto detection thresholds. See the description of the struct for specifics.|
|status|[DiscordCallStatus](general#discordcallstatus)|The current call status.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordCallInfoHandle

**Discord Class**: [discordpp::CallInfoHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1CallInfoHandle.html)

This is a convenience struct that represents the state of a single Discord call in a lobby.

This struct is referenced by the following structs:

* [DiscordLobbyHandle](general#discordlobbyhandle)

<br>

|Member|Type|Description|
|----|----|----|
|channel_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby ID of the call.|
|guild_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The lobby ID of the call.|
|participants|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array holding the user IDs of the participants in the call.|
|voice_state_handles|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [DiscordCallVoiceStateEntry](general#discordcallvoicestateentry)|An array holding the voice states of all users so you can know if they have muted or deafened themselves.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordUserHandle

**Discord Struct**: [discordpp::UserHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1UserHandle.html)

This struct represents a single user on Discord that the SDK knows about and contains basic account information for them such as ID, name, and avatar, as well as their "status" information which includes both whether they are online/offline/etc as well as whether they are playing this game.

This struct is referenced by the following functions:

* [discord_social_client_search_friends_by_username](client#discord_social_client_search_friends_by_username)
* [discord_social_client_get_current_user](client#discord_social_client_get_current_user)
* [discord_social_client_get_user](client#discord_social_client_get_user)

This struct is referenced by the following structs:

* [DiscordRelationshipHandle](general#discordrelationshiphandle)
* [DiscordLobbyMemberHandle](general#discordlobbymemberhandle)
* [DiscordMessageHandle](general#discordmessagehandle)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of this user.|
|username|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The globally unique username of this user.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's preferred name, if one is set, otherwise their unique username.|
|avatar|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The hash of the user's Discord profile avatar, if one is set.|
|avatar_type|[DiscordAvatarType](general#discordavatartype)|The desired type of avatar URL to generate for a User.|
|avatar_type_string|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The avatar type as a string.|
|avatar_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A CDN URL to the user's Discord profile avatar.|
|global_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The preferred display name of this user, if one is set.|
|is_provisional|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if this user is a provisional account, `false` otherwise.|
|status|[DiscordStatusType](general#discordstatustype)|The user's online/offline/idle status.|
|game_activity|[DiscordActivity](general#discordactivity)|Holds the user's rich presence activity that is associated with the current game, if one is set.|
|relationship|[DiscordRelationshipSnapshot](general#discordrelationshipsnapshot)|Holds a reference to the RelationshipHandle between the currently authenticated user and this user, if any.|
|user_application_profiles|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [DiscordUserApplicationProfileHandle](general#discorduserapplicationprofilehandle)|Holds a list of UserApplicationProfileHandles for this user. Currently, a user can only have a single profile per application, so this list will always contain at most one UserApplicationProfileHandle.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordRelationshipHandle

**Discord Class**: [discordpp::RelationshipHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1RelationshipHandle.html)

A RelationshipHandle represents the relationship between the current user and a target user on Discord. Relationships include friends, blocked users, and friend invites.

This struct is referenced by the following functions:

* [discord_social_client_get_relationship_handle](client#discord_social_client_get_relationship_handle)
* [discord_social_client_get_relationships](client#discord_social_client_get_relationships)
* [discord_social_client_get_relationships_by_group](client#discord_social_client_get_relationships_by_group)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the target user in this relationship.|
|discord_relationship_type|[DiscordRelationshipType](general#discordrelationshiptype)|The type of the Discord relationship.|
|game_relationship_type|[DiscordRelationshipType](general#discordrelationshiptype)|The type of the Game relationship.|
|is_spam_request|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this relationship is a spam request.|
|user|[DiscordUserHandle](general#discorduserhandle)|A handle to the target user in this relationship, if one is available.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordLobbyMemberHandle

**Discord Class**: [discordpp::LobbyMemberHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1LobbyMemberHandle.html)

This struct represents the state of a single user in a Lobby.

This struct is referenced by the following structs:

* [DiscordLobbyHandle](general#discordlobbyhandle)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID of the lobby member.|
|can_link_lobby|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the user is allowed to link a channel to this lobby, `false` otherwise. This flag can only be set via the server API.|
|connected|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the user is currently connected to the lobby, `false` otherwise.|
|user|[DiscordUserHandle](general#discorduserhandle)|The UserHandle of the lobby member.|
|metadata|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|Metadata is a set of string key/value pairs that the game developer can use.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordLobbyHandle

**Discord Class**: [discordpp::LobbyHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1LobbyHandle.html)

This struct represents a single lobby in the SDK. A lobby can be thought of as just an arbitrary, developer-controlled group of users that can communicate with each other.

This struct is referenced by the following functions:

* [discord_social_client_get_lobby_handle](client#discord_social_client_get_lobby_handle)

This struct is referenced by the following structs:

* [DiscordMessageHandle](general#discordmessagehandle)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the lobby.|
|lobby_member_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An array of the user IDs that are members of this lobby.|
|lobby_members|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [DiscordLobbyMemberHandle](general#discordlobbymemberhandle)|An array holding the LobbyMemberHandle objects for each member of this lobby.|
|call_info_handle|[DiscordCallInfoHandle](general#discordcallinfohandle)|A reference to the CallInfoHandle if there is an active voice call in this lobby.|
|linked_channel|[DiscordLinkedChannel](general#discordlinkedchannel)|Information about the channel linked to this lobby, if any.|
|metadata|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|Any developer supplied metadata for this lobby.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# DiscordMessageHandle

**Discord Class**: [discordpp::MessageHandle](https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1MessageHandle.html)

A MessageHandle represents a single message received by the SDK.

This struct is referenced by the following functions:

* [discord_social_client_get_message_handle](client#discord_social_client_get_message_handle)
* [discord_social_client_get_lobby_messages_with_limit](client#discord_social_client_get_lobby_messages_with_limit)
* [discord_social_client_get_user_messages_with_limit](client#discord_social_client_get_user_messages_with_limit)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of this message.|
|author|[DiscordUserHandle](general#discorduserhandle)|The UserHandle for the author of this message.|
|author_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID of the user who sent this message.|
|channel|[DiscordChannelHandle](general#discordchannelhandle)|The ChannelHandle for the channel this message was sent in.|
|channel_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel ID this message was sent in.|
|disclosure_type|[DiscordDisclosureTypes](general#discorddisclosuretypes)|If this is an auto-generated message that is explaining some integration behavior to users, this will hold the type of disclosure so you can customize it.|
|lobby|[DiscordLobbyHandle](general#discordlobbyhandle)|The LobbyHandle this message was sent in, if it was sent in a lobby.|
|content|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The content of this message, if any.|
|edited_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp in millis since the epoch when the message was most recently edited.|
|metadata|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|Any metadata the developer included with this message.|
|additional_content|[DiscordAdditionalContent](general#discordadditionalcontent)|If the message contains non-text content, such as images, videos, embeds, polls, etc., this will hold information about that content.|
|raw_content|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The content of this message, if any, but without replacing any markup from emojis and mentions.|
|recipient|[DiscordUserHandle](general#discorduserhandle)|The UserHandle for the other participant in a DM, if this message was sent in a DM.|
|recipient_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|When this message was sent in a DM or Ephemeral DM, this will hold the ID of the other user in that DM.|
|sent_from_game|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Holds `true` if this message was sent in-game, otherwise `false` (i.e. from Discord itself). If you are using parent / child applications, this will be `true` if the message was sent from any child application.|
|sent_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp in millis since the epoch when the message was sent.|
|application_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The application ID associated with this message, if any. You can use this to identify if the message was sent from another child application in your catalog.|
|moderation_metadata|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|Any moderation metadata the developer set on this message.|

<br>


---
