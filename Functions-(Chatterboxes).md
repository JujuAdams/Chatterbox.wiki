### `chatterbox_create([filename], [singletonText])`

*Returns:* A new [chatterbox](Chatterboxes)

|Name             |Datatype|Purpose                                                                                                                         |
|-----------------|--------|--------------------------------------------------------------------------------------------------------------------------------|
|`[filename]`     |string  |[Source file](Source-Files) to target. If not specified, the default [source file](Source-Files) will be used (the first [source file](Source-Files) that was [loaded](https://github.com/JujuAdams/Chatterbox/wiki/Functions-(Setup)#chatterbox_loadfilename) into Chatterbox)|
|`[singletonText]`|boolean |Whether content is revealed one line at a time (see below). If not specified, [`CHATTERBOX_DEFAULT_SINGLETON`](Functions-(Setup)#__chatterbox_config) is used instead|

&nbsp;

&nbsp;

### `is_chatterbox(value)`

*Returns:* Boolean, whether the given value is a [chatterbox](Chatterboxes)

|Name   |Datatype|Purpose           |
|-------|--------|------------------|
|`value`|any     |The value to check|