### `chatterbox_goto(chatterbox, nodeTitle)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`nodeTitle` |string                    |Yarn node to jump to                    |

This function jumps to a specific node in a [source file](Source-Files).

&nbsp;

&nbsp;

### `chatterbox_select(chatterbox, optionIndex)`

*Returns:* N/A (`undefined`)

|Name         |Datatype                  |Purpose                                                                                      |
|-------------|--------------------------|---------------------------------------------------------------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target                                                     |
|`optionIndex`|integer                   |Option to select, as detailed by [`chatterbox_get_option()`](https://github.com/JujuAdams/Chatterbox/wiki/Functions-(Getters)#chatterbox_get_optionchatterbox-optionindex)|

This function selects an option, either defined by a Yarn shortcut (`->`) or a Yarn option (`[[text|node]]`).

&nbsp;

&nbsp;

### `chatterbox_continue(chatterbox)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

Advances dialogue in a chatterbox that's "waiting", either due to a Yarn `<<wait>>` command or singleton behaviour.