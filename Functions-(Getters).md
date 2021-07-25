### `ChatterboxGetVisited(nodeTitle, [filename])`

*Returns:* Boolean, whether the given node has been visited

|Name        |Datatype|Purpose                                                                                  |
|------------|--------|-----------------------------------------------------------------------------------------|
|`nodeTile`  |string  |Name of the node to check                                                                |
|`[filename]`|string  |Name of the [source file](Source-Files) to check. Defaults to a blank string, no filename|

&nbsp;

&nbsp;

### `ChatterboxGetContent(chatterbox, contentIndex)`

*Returns:* String, content with the given index

|Name          |Datatype                  |Purpose                                 |
|--------------|--------------------------|----------------------------------------|
|`chatterbox`  |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`contentIndex`|integer                   |Content item to return                  |

&nbsp;

&nbsp;

### `ChatterboxGetContentMetadata(chatterbox, contentIndex)`

*Returns:* Array, the metadata tags associated with the content

|Name          |Datatype                  |Purpose                                 |
|--------------|--------------------------|----------------------------------------|
|`chatterbox`  |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`contentIndex`|integer                   |Content item to return                  |

&nbsp;

&nbsp;

### `ChatterboxGetContentCount(chatterbox)`

*Returns:* Integer, the total number of content strings in the given [chatterbox](Chatterboxes)

|Name          |Datatype                  |Purpose                                 |
|--------------|--------------------------|----------------------------------------|
|`chatterbox`  |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

&nbsp;

&nbsp;

### `ChatterboxGetOption(chatterbox, optionIndex)`

*Returns:* String, option with the given index

|Name         |Datatype                  |Purpose                                 |
|-------------|--------------------------|----------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`optionIndex`|integer                   |Option item to return                   |

&nbsp;

&nbsp;

### `ChatterboxGetOptionMetadata(chatterbox, optionIndex)`

*Returns:* String, the metadata tags associated with the option

|Name         |Datatype                  |Purpose                                 |
|-------------|--------------------------|----------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`optionIndex`|integer                   |Option item to return                   |

&nbsp;

&nbsp;

### `ChatterboxGetOptionConditionBool(chatterbox, optionIndex)`

*Returns:* Boolean, whether the option's if-statement passed

|Name         |Datatype                  |Purpose                                 |
|-------------|--------------------------|----------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`optionIndex`|integer                   |Option item to return                   |

If the option had no if-statement associated with it then this function will always return `true`.

&nbsp;

&nbsp;

### `ChatterboxGetOptionCount(chatterbox)`

*Returns:* Integer, the total number of option strings in the given [chatterbox](Chatterboxes)

|Name          |Datatype                  |Purpose                                 |
|--------------|--------------------------|----------------------------------------|
|`chatterbox`  |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

&nbsp;

&nbsp;

### `ChatterboxGetCurrent(chatterbox)`

*Returns:* String, the name of the node that the given [chatterbox](Chatterboxes) is currently on

|Name          |Datatype                  |Purpose                                 |
|--------------|--------------------------|----------------------------------------|
|`chatterbox`  |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

&nbsp;

&nbsp;

### `ChatterboxGetCurrentMetadata(chatterbox)`

*Returns:* Array, the metadata associated with the node

|Name          |Datatype                  |Purpose                                 |
|--------------|--------------------------|----------------------------------------|
|`chatterbox`  |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

&nbsp;

&nbsp;

### `ChatterboxGetCurrentSource(chatterbox)`

*Returns:* String, the name of the source that the given [chatterbox](Chatterboxes) is currently on

|Name          |Datatype                  |Purpose                                 |
|--------------|--------------------------|----------------------------------------|
|`chatterbox`  |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|