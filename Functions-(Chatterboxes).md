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