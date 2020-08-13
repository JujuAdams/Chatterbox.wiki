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