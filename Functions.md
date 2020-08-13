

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