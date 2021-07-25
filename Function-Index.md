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
- [`ChatterboxGetContentCount(chatterbox)`](Functions-(Getters)#chatterboxgetcontentcountchatterbox)
- [`ChatterboxGetOption(chatterbox, optionIndex)`](Functions-(Getters)#chatterboxgetoptionchatterbox-optionindex)
- [`ChatterboxGetOptionMetadata(chatterbox, optionIndex)`](Functions-(Getters)#chatterboxgetoptionmetadatachatterbox-optionindex)
- [`ChatterboxGetOptionConditionBool(chatterbox, optionIndex)`](Functions-(Getters)#chatterboxgetoptionconditionboolchatterbox-optionindex)
- [`ChatterboxGetOptionCount(chatterbox)`](Functions-(Getters)#chatterboxgetoptioncountchatterbox)
- [`ChatterboxGetCurrent(chatterbox)`](Functions-(Getters)#chatterboxgetcurrentchatterbox)
- [`ChatterboxGetCurrentMetadata(chatterbox)`](Functions-(Getters)#chatterboxgetcurrentmetadatachatterbox)
- [`ChatterboxGetCurrentSource(chatterbox)`](Functions-(Getters)#chatterboxgetcurrentsourcechatterbox)

### [Flow](Functions-(Flow))

- [`ChatterboxJump(chatterbox, nodeTitle, [filename])`](Functions-(Flow)#chatterboxjumpchatterbox-nodetitle-filename)
- [`ChatterboxSelect(chatterbox, optionIndex)`](Functions-(Flow)#chatterboxselectchatterbox-optionindex)
- [`ChatterboxContinue(chatterbox)`](Functions-(Flow)#chatterboxcontinuechatterbox)
- [`ChatterboxIsWaiting(chatterbox)`](Functions-(Chatterboxes)#chatterboxiswaitingchatterbox)
- [`ChatterboxIsStopped(chatterbox)`](Functions-(Chatterboxes)#chatterboxisstoppedchatterbox)
- [`ChatterboxFastForward(chatterbox)`](Functions-(Flow)#chatterboxfastforwardchatterbox)

### [Variables](Functions-(Variables))

- [`ChatterboxVariableGet(name)`](Functions-(Variables)#chatterboxvariableget-name)
- [`ChatterboxVariableSet(name, value)`](Functions-(Variables)#chatterboxvariableget-name-value)
- [`ChatterboxVariablesExport()`](Functions-(Variables)#chatterboxvariablesexport)
- [`ChatterboxVariablesImport(string)`](Functions-(Variables)#chatterboxvariablesimportstring)
- [`ChatterboxVariableFind(substring, mode, caseSensitive)`](Functions-(Variables)#chatterboxvariablefindsubstring-mode-casesensitive)