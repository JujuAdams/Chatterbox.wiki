### `ChatterboxJump(chatterbox, nodeTitle, [filename])`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`nodeTitle` |string                    |Name of the node to jump to             |
|`[filename]`|string                    |[Source file](Source-Files) to target. If not specified, the current [source file](Source-Files) for the [chatterbox](Chatterboxes) will be used|

This function jumps to a specific node in a [source file](Source-Files).

&nbsp;

&nbsp;

### `ChatterboxSelect(chatterbox, optionIndex)`

*Returns:* N/A (`undefined`)

|Name         |Datatype                  |Purpose                                                                                      |
|-------------|--------------------------|---------------------------------------------------------------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target                                                     |
|`optionIndex`|integer                   |Option to select, as detailed by [`chatterbox_get_option()`](Functions-(Getters)#chatterboxgetoptionchatterbox-optionindex)|

This function selects an option as defined by a Yarn shortcut (`->`).

&nbsp;

&nbsp;

### `ChatterboxContinue(chatterbox)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

Advances dialogue in a chatterbox that's "waiting", either due to a Yarn `<<wait>>` command or singleton behaviour.

&nbsp;

&nbsp;

### `ChatterboxIsWaiting(chatterbox)`

*Returns:* Boolean, whether the given [chatterbox](Chatterboxes) is in a "waiting" state, either due to a Yarn `<<wait>>` command or singleton behaviour

|Name         |Datatype                  |Purpose                                 |
|-------------|--------------------------|----------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

&nbsp;

&nbsp;

### `ChatterboxIsStopped(chatterbox)`

*Returns:* Boolean, whether a [chatterbox](Chatterboxes) has stopped, either due to a `<<stop>>` command or because it has run out of content to display

|Name         |Datatype                  |Purpose                                 |
|-------------|--------------------------|----------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

&nbsp;

&nbsp;

### `chatterboxFastForward(chatterbox)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

Essentially a super-charged version of [`ChatterboxContinue()`](Functions-(Flow)#chatterboxcontinuechatterbox). Advances dialogue in a chatterbox all the way until the next occasion where the player is prompted to make a decision i.e. where options are being displayed and [`ChatterboxSelect()`](Functions-(Flow)#chatterboxselectchatterbox-optionindex) would be used.