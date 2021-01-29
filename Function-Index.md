### [Setup](Functions-(Setup))

- [`__chatterbox_config()`](Functions-(Setup)#__chatterbox_config)
- [`chatterbox_load_from_file(filename, [aliasName])`](Functions-(Setup)#chatterbox_load_from_filefilename-aliasname)
- [`chatterbox_load_from_string(filename, string)`](Functions-(Setup)#chatterbox_load_from_stringfilename-string)
- [`chatterbox_load_from_buffer(filename, buffer)`](Functions-(Setup)#chatterbox_load_from_bufferfilename-buffer)
- [`chatterbox_unload(filename)`](Functions-(Setup)#chatterbox_unloadfilename)
- [`chatterbox_is_loaded(filename)`](Functions-(Setup)#chatterbox_is_loadedfilename)
- [`chatterbox_add_function(name, function)`](Functions-(Setup)#chatterbox_add_functionname-function)
- [`chatterbox_add_findreplace(oldString, newString)`](Functions-(Setup)#chatterbox_add_findreplaceoldstring-newstring)

### [Chatterboxes](Functions-(Chatterboxes))

- [`chatterbox_create([filename], [singletonText])`](Functions-(Chatterboxes)#chatterbox_createfilename-singletontext)
- [`is_chatterbox(value)`](Functions-(Chatterboxes)#is_chatterboxvalue)
- [`chatterbox_is_waiting(chatterbox)`](Functions-(Chatterboxes)#chatterbox_is_waitingchatterbox)
- [`chatterbox_is_stopped(chatterbox)`](Functions-(Chatterboxes)#chatterbox_is_stoppedchatterbox)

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
- [`chatterbox_fast_forward(chatterbox)`](Functions-(Flow)#chatterbox_fast_forwardchatterbox)