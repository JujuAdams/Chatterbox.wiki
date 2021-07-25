### [Setup](Functions-(Setup))

- [`__ChatterboxConfig()`](Functions-(Setup)#__chatterboxconfig)
- [`ChatterboxLoadFromFile(filename, [aliasName])`](Functions-(Setup)#chatterboxloadfromfilefilename-aliasname)
- [`ChatterboxLoadFromString(filename, string)`](Functions-(Setup)#chatterboxloadfromstringfilename-string)
- [`ChatterboxLoadFromBuffer(filename, buffer)`](Functions-(Setup)#chatterboxloadfrombufferfilename-buffer)
- [`ChatterboxUnload(filename)`](Functions-(Setup)#chatterboxunloadfilename)
- [`ChatterboxIsLoaded(filename)`](Functions-(Setup)#chatterboxisloadedfilename)
- [`ChatterboxAddFunction(name, function)`](Functions-(Setup)#chatterboxaddfunctionname-function)
- [`ChatterboxAddFindReplace(oldString, newString)`](Functions-(Setup)#chatterboxaddfindreplaceoldstring-newstring)
- [`ChatterboxSourceNodeExists(sourceName, noteTitle)`](Functions-(Setup)#chatterboxsourcenodeexistssourcename-nodetitle)
- [`ChatterboxSourceNodeCount(sourceName)`](Functions-(Setup)#chatterboxsourcenodecountsourcename)
- [`ChatterboxSourceGetTags(sourceName)`](Functions-(Setup)#chatterboxsourcegettagssourceName)

### [Chatterboxes](Functions-(Chatterboxes))

- [`ChatterboxCreate([filename], [singletonText], [localScope])`](Functions-(Chatterboxes)#chatterboxcreatefilename-singletontext-localscope)
- [`IsChatterbox(value)`](Functions-(Chatterboxes)#ischatterboxvalue)

### [Getters](Functions-(Getters))

- [`chatterbox_get_content(chatterbox, contentIndex)`](Functions-(Getters)#chatterbox_get_contentchatterbox-contentindex)
- [`chatterbox_get_content_count(chatterbox)`](Functions-(Getters)#chatterbox_get_content_count)
- [`chatterbox_get_option(chatterbox, optionIndex)`](Functions-(Getters)#chatterbox_get_optionchatterbox-optionindex)
- [`chatterbox_get_option_count(chatterbox)`](Functions-(Getters)#chatterbox_get_option_count)
- [`chatterbox_visited(nodeTitle, [filename])`](Functions-(Getters)#chatterbox_visitednodeTitle-filename)
- [`chatterbox_get_current(chatterbox)`](Functions-(Getters)#chatterbox_get_currentchatterbox)

### [Flow](Functions-(Flow))

- [`chatterbox_goto(chatterbox, nodeTitle, [filename])`](Functions-(Flow)#chatterbox_gotochatterbox-nodetitle-filename)
- [`chatterbox_select(chatterbox, optionIndex)`](Functions-(Flow)#chatterbox_selectchatterbox-optionindex)
- [`chatterbox_continue(chatterbox)`](Functions-(Flow)#chatterbox_continuechatterbox)
- [`chatterbox_is_waiting(chatterbox)`](Functions-(Chatterboxes)#chatterbox_is_waitingchatterbox)
- [`chatterbox_is_stopped(chatterbox)`](Functions-(Chatterboxes)#chatterbox_is_stoppedchatterbox)
- [`chatterbox_fast_forward(chatterbox)`](Functions-(Flow)#chatterbox_fast_forwardchatterbox)