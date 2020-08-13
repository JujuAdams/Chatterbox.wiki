### `__chatterbox_config()`

*Returns:* N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

This script holds a number of macros that customise the behaviour of Chatterbox. `__chatterbox_config()` never needs to be directly called in code, but the script and the macros it contains must be present in a project for Chatterbox to work.

**You should edit this script to customise Chatterbox for your own purposes.**

&nbsp;

&nbsp;

### `chatterbox_load(filename)`

*Returns:* N/A (`undefined`)

|Name      |Datatype|Purpose                                                 |
|----------|--------|--------------------------------------------------------|
|`filename`|string  |Name of the file to add as a [source file](Source-Files)|

&nbsp;

&nbsp;

### `chatterbox_add_function(name, function)`

*Returns:* Boolean, whether the function was added successfully

|Name      |Datatype       |Purpose                            |
|----------|---------------|-----------------------------------|
|`name`    |string         |Function name to use in Yarn script|
|`function`|function/method|GML function to call               |

Adds a custom function that can be called by Yarn expressions.

Custom functions can return values, but they should be **numbers** or **strings**.

GML:
```
chatterbox_load("example.json");
chatterbox_add_function("AmIDead", am_i_dead);
```

Yarn:
```
Am I dead?
<<if AmIDead("player")>>
	Yup. Definitely dead.
<<else>>
	No, not yet!
<<endif>>
```

This example shows how the script `am_i_dead()` is called by Chatterbox in an if statement. The value returned from `am_i_dead()` determines which text is displayed.

Parameters for custom functions executed by Yarn script should be separated by spaces. The parameters are passed into the given function as an array of values as `argument0`.

Custom functions can be added at any point but should be added before loading in any source files.

&nbsp;

&nbsp;

### `chatterbox_add_findreplace(oldString, newString)`

*Returns:* N/A (`undefined`)

|Name       |Datatype|Purpose                                                |
|-----------|--------|-------------------------------------------------------|
|`oldString`|string  |String to search for in a [source file](Source-Files)  |
|`newString`|string  |String that replaces all instances of the search string|

Findreplace operations can be defined at any point but should be added before loading in any source files.

&nbsp;

&nbsp;

### `chatterbox_create([filename], [singletonText])`

*Returns:* A new [chatterbox](Chatterbox)

|Name             |Datatype|Purpose                                                                                                                         |
|-----------------|--------|--------------------------------------------------------------------------------------------------------------------------------|
|`[filename]`     |string  |[Source file](Source-Files) to target. If not specified, the first [source file](Source-Files) added will be used               |
|`[singletonText]`|boolean |Whether content is revealed one line at a time (see below). If not specified, [`CHATTERBOX_DEFAULT_SINGLETON`](Functions#__chatterbox_config) is used instead|

&nbsp;

&nbsp;

### `is_chatterbox(value)`

*Returns:* Boolean, whether the given value is a [chatterbox](Chatterbox)

|Name   |Datatype|Purpose           |
|-------|--------|------------------|
|`value`|any     |The value to check|

&nbsp;

&nbsp;

### `chatterbox_goto(chatterbox, nodeTitle)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                |Purpose                               |
|------------|------------------------|--------------------------------------|
|`chatterbox`|[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|
|`nodeTitle` |string                  |Yarn node to jump to                  |

&nbsp;

&nbsp;

### `chatterbox_select(chatterbox, optionIndex)`

*Returns:* N/A (`undefined`)

|Name         |Datatype                |Purpose                                                                                      |
|-------------|------------------------|---------------------------------------------------------------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target                                                       |
|`optionIndex`|integer                 |Option to select, as detailed by [`chatterbox_get_option()`](Functions#chatterbox_get_option)|

&nbsp;

&nbsp;

### `chatterbox_continue(chatterbox)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                |Purpose                               |
|------------|------------------------|--------------------------------------|
|`chatterbox`|[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

Advances dialogue in a chatterbox that's "waiting", either due to a Yarn `<<wait>>` command or singleton behaviour.

&nbsp;

&nbsp;

### `chatterbox_get_content(chatterbox, contentIndex)`

*Returns:* String, content with the given index

|Name          |Datatype                |Purpose                               |
|--------------|------------------------|--------------------------------------|
|`chatterbox`  |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|
|`contentIndex`|integer                 |Content item to return                |

&nbsp;

&nbsp;

### `chatterbox_get_content_count()`

*Returns:* Integer, the total number of content strings in the given [chatterbox](Chatterbox)

|Name          |Datatype                |Purpose                               |
|--------------|------------------------|--------------------------------------|
|`chatterbox`  |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

&nbsp;

&nbsp;

### `chatterbox_get_option(chatterbox, optionIndex)`

*Returns:* String, option with the given index

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|
|`optionIndex`|integer                 |Option item to return                 |

&nbsp;

&nbsp;

### `chatterbox_get_option_count()`

*Returns:* Integer, the total number of option strings in the given [chatterbox](Chatterbox)

|Name          |Datatype                |Purpose                               |
|--------------|------------------------|--------------------------------------|
|`chatterbox`  |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

&nbsp;

&nbsp;

### `chatterbox_is_waiting()`

*Returns:* Boolean, whether the given [chatterbox](Chatterbox) is in a "waiting" state, either due to a Yarn `<<wait>>` command or singleton behaviour

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

&nbsp;

&nbsp;

### `chatterbox_is_stopped()`

*Returns:* Boolean, whether a [chatterbox](Chatterbox) has stopped, either due to a `<<stop>>` command or because it has run out of content to display

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|