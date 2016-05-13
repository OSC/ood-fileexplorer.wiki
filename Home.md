### Current Cloud Commander

New features we want now

|Feature|Cost (hrs)|
|:-------|---:|
|**[editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70)**|16|
|hide/show owner/mode columns|8|
|hide/show dotfiles|8|
|sorting columns|16|
|show "clipboard" contents (copy paste) - would we omit this in our own file browser? |24|
|tree folder view|40|
|drag and drop (makes more sense after tree view)|40|
|detail view of file metadata (needs more design/requirements first) |?|
|stop users from uploading very large files and tell them to use sftp instead |?|
|**total**|**152**|

Defects to fix now

|Feature|Cost (hrs)|
|:-------|---:|
|~~select multiple broken~~|0|
|~~arrow keys~~|0|
|new file should warn if you are saving over a preexisting file - or change to touch file?|?|
|upload robustness (i don't know how to estimate this) |?|
|large file upload taking too much space in var |?|


Features too expensive to consider adding to Cloud Commander

|Feature|Cost (hrs)|
|:-------|---:|
|embed/file picker mode (select a file or directory) |?|
|finer grained cache management for assets |?|



### Cost of building a new one from scratch

Steps to implement to previous state

|Feature|Cost (hrs)|
|:-------|---:|
|Custom sorting to sort directories, keep .. at top |2|
|Update history to use push state + verify back button updates properly |4|
|Capture event drag to desktop |2|
|Capture event drag from desktop to file browser |2|
|implement file upload for 1 or more files on upload control (with progress bars display - we already did this) |16|
|implement file upload for 1 or more files on drop to browser |4|
|implement multi-select multiple files (instead of single files) or use select extension |4|
|implement download selected file(s) when clicking download button |2|
|implement open in terminal when clicking btn |1|
|implement delete selected files when clicking button |2|
|implement rename selected file when clicking button |2|
|**total**|**41**|

Adding new features

|Feature|Cost (hrs)|
|:-------|---:|
|**[editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70)**|16|
|hide/show owner/mode columns|8|
|hide/show dotfiles|8|
|~~sorting columns~~|0|
|stop users from uploading very large files and tell them to use sftp instead |16|
|tree folder view|24|
|drag and drop (makes more sense after tree view)|24|
|detail view of file metadata (needs more design/requirements first) |?|
|show "clipboard" contents (copy paste) - do we do this? |?|


Other
|Feature|Cost (hrs)|
|:-------|---:|
|optionally implement replacement for cloud commander API in Rails or Node (only the API calls used) |24|
|multi-browser testing and bug fixing |24|


### Benefits of rolling our own in the future

1. We can start by using the cloudcommander backend to save time
2. We can provide our own backend in the future that gives more information for each file, that can be optimized for our needs
3. We get the alternate striped rows for free because we would start with datatables or use an actual table
4. Practically get robust sorting and selection and table styling for free from datatables, asset cache management for free from Rails

### Proposal

We finish with these features using Cloud Commander and call it 1.0:

We build 2.0 using our own code from scratch in Ruby or Node/CSS/JavaScript after a clear design:
