### Current Cloud Commander

New features we want now **that we are going to do now**

|Feature|Estimated Cost (hrs)|Actual Cost (hrs)|
|:-------|---:|---:|
|**[editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70)**|16|**12** - more to do|
|hide/show owner/mode columns|8|?|
|hide/show dotfiles|8|**8+** - more to do|
|tree folder view|16|**32**|
|show "clipboard" contents (copy paste) - **maybe**? then add the clear clipboard to it too |?|?|

New features we want

|Feature|Estimated Cost (hrs)|
|:-------|---:|
|sorting columns|16|
|drag and drop (makes more sense after tree view)|40|
|detail view of file metadata (needs more design/requirements first) |?|
|stop users from uploading very large files and tell them to use sftp instead |?|
|modify file permissions (how would we implement this? maybe after hide/show mode column)|?|
|Open [editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70) in bootstrap modal directly from file explorer |?|
|**total**|**152**|

Defects to fix now

|Feature|Estimated Cost (hrs)|
|:-------|---:|
|~~select multiple broken~~|0|
|~~arrow keys~~|0|
|new file should warn if you are saving over a preexisting file - or change to touch file?|?|
|upload robustness (i don't know how to estimate this) |?|
|large file upload taking too much space in var |?|


Features too expensive to consider adding to Cloud Commander

|Feature|Estimated Cost (hrs)|
|:-------|---:|
|file picker mode in full screen app (with redir) |?|
|file browser embeded in other app |?|
|file picker embeded in bootstrap modal |?| 
|finer grained cache management for assets |?|



### Cost of building a custom solution (v2 - cloud commander without the cruft)

Steps to implement to previous state

|Feature|Estimated Cost (hrs)|
|:-------|---:|
|Rewrite current prototype |4|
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
|multi-browser testing and bug fixing |24|
|clipboard feature? (copy files list to clipboard, paste elsewhere causes copy)|?|
|**total**|**65** (41+24 testing)|

Adding new features

|Feature|Estimated Cost (hrs)|
|:-------|---:|
|**[editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70)**|16|
|hide/show owner/mode columns|4|
|hide/show dotfiles|4|
|~~sorting columns~~|0|
|stop users from uploading very large files and tell them to use sftp instead |8|
|tree folder view|24|
|drag and drop (makes more sense after tree view)|24|
|detail view of file metadata (needs more design/requirements first) |?|
|show "clipboard" contents (copy paste) - do we do this? |?|
|modify file permissions (how would we implement this? maybe after hide/show mode column)|?|
|**total**|**80**|


Other

|Feature|Estimated Cost (hrs)|
|:-------|---:|
|optionally implement replacement for cloud commander API in Rails or Node (only the API calls used) |24|
|file picker mode in full screen app (with redir) |16|
|file browser embeded in other app |16|
|file picker embeded in bootstrap modal |16| 
|Open [editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70) in bootstrap modal directly from file explorer |16|
|**total**|**72**|

### Benefits of rolling our own in the future

1. We can start by using the cloudcommander backend to save time
2. We can provide our own backend in the future that gives more information for each file, that can be optimized for our needs
3. We get the alternate striped rows for free because we would start with datatables or use an actual table
4. Practically get robust sorting and selection and table styling for free from datatables, asset cache management for free from Rails
5. Easier to implement white list of directories you can root the file explorer from
6. Can easily embed the file explore into the dashboard so the dashboard menu is above it
7. Much less code to manage, all in one place.
8. Having the ability to embed a file explorer in an app or a file picker in a modal in an app could be a game changer in terms of app usability (imagine a file explorer embeded in the details view of a job in job constructor etc.)
9. A lot more control over the presentation in the future

### Proposal

We finish with these features using Cloud Commander and call it 1.0:

|Feature|Cost (hrs)|
|:-------|---:|
|**[editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70)**|16|
|hide/show owner/mode columns|8|
|hide/show dotfiles|8|
|tree folder view (if it is less expensive than this) |40|

The goal would be at the end of May 20th 1.0 is feature complete with no more work to be done on it.


We build 2.0 using our own code from scratch in Ruby or Node/CSS/JavaScript after we do a clear design.