<a id="top"></a>

# Core

## Functions

* [`Discord_Core_Create`](#discord_core_create)
* [`Discord_Core_RunCallbacks`](#discord_core_runcallbacks)

## Constants

* [`Discord_OK`](#discord_ok)

<br />

# Functions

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

> [bool](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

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

# Constants

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## Discord_OK

|Constant|Value|Description|
|---|---|---|
|Discord_OK|0|A constant that indicates that the result is OK.|

<br />
<br />