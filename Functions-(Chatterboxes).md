### `ChatterboxCreate([filename], [singletonText]), [localScope])`

*Returns:* A new [chatterbox](Chatterboxes)

|Name             |Datatype       |Purpose                                                                                                                                                                                                                           |
|-----------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`[filename]`     |string         |[Source file](Source-Files) to target. If not specified, the default [source file](Source-Files) will be used (the first [source file](Source-Files) that was [loaded](Functions-(Setup)#chatterbox_loadfilename) into Chatterbox)|
|`[singletonText]`|boolean        |Whether content is revealed one line at a time (see below). If not specified, [`CHATTERBOX_DEFAULT_SINGLETON`](Functions-(Setup)#__chatterbox_config) is used instead                                                             |
|`[localScope]`   |instance/struct|Scope to execute Yarn function calls in                                                                                                                                                                                           |

If `singletonText` is set to `true` then dialogue will be outputted one line at a time. This is typical behaviour for RPGs like Pokémon or Final Fantasy where characters talk one at a time. Only one piece of dialogue will be shown at a time.

However, if `singletonText` is set to `false` then dialogue will be outputted multiple lines at a time. More modern narrative games, especially those by Inkle or Failbetter, tend to show larger blocks of text. Content will be stacked up until Chatterbox reaches a command that requires user input: a shortcut, an option, or a `<<stop>>` or `<<wait>>` command.

&nbsp;

&nbsp;

### `IsChatterbox(value)`

*Returns:* Boolean, whether the given value is a [chatterbox](Chatterboxes)

|Name   |Datatype|Purpose           |
|-------|--------|------------------|
|`value`|any     |The value to check|