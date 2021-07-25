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

- [`ChatterboxGetVisited(nodeTitle, [filename])`](Functions-(Getters)#chatterboxgetvisitednodetitle-filename)
- [`ChatterboxGetContent(chatterbox, contentIndex)`](Functions-(Getters)#chatterboxgetcontentchatterbox-contentindex)
- [`ChatterboxGetContentMetadata(chatterbox, contentIndex)`](Functions-(Getters)#chatterboxgetcontentmetadatachatterbox-contentindex)
- [`ChatterboxGetContentCount(chatterbox)`](Functions-(Getters)#chatterboxgetcontentcount)
- [`ChatterboxGetOption(chatterbox, optionIndex)`](Functions-(Getters)#chatterboxgetoptionchatterbox-optionindex)
- [`ChatterboxGetOptionMetadata(chatterbox, optionIndex)`](Functions-(Getters)#chatterboxgetoptionmetadatachatterbox-optionindex)
- [`ChatterboxGetOptionConditionBool(chatterbox, optionIndex)`](Functions-(Getters)#chatterboxgetoptionconditionboolchatterbox-optionindex)
- [`ChatterboxGetOptionCount(chatterbox)`](Functions-(Getters)#chatterboxgetoptioncount)
- [`ChatterboxGetCurrent(chatterbox)`](Functions-(Getters)#chatterboxgetcurrentchatterbox)

### [Flow](Functions-(Flow))

- [`chatterbox_goto(chatterbox, nodeTitle, [filename])`](Functions-(Flow)#chatterbox_gotochatterbox-nodetitle-filename)
- [`chatterbox_select(chatterbox, optionIndex)`](Functions-(Flow)#chatterbox_selectchatterbox-optionindex)
- [`chatterbox_continue(chatterbox)`](Functions-(Flow)#chatterbox_continuechatterbox)
- [`chatterbox_is_waiting(chatterbox)`](Functions-(Chatterboxes)#chatterbox_is_waitingchatterbox)
- [`chatterbox_is_stopped(chatterbox)`](Functions-(Chatterboxes)#chatterbox_is_stoppedchatterbox)
- [`chatterbox_fast_forward(chatterbox)`](Functions-(Flow)#chatterbox_fast_forwardchatterbox)