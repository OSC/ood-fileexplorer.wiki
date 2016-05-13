### Current Cloud Commander

New features we want now

|Feature|Cost (hrs)|
|:-------|---:|
|hide/show dotfiles|?|
|tree folder view|?|
|[editor](https://github.com/AweSim-OSC/osc-fileexplorer/issues/70)|?|
|sorting columns|?|
|hide/show owner/mode columns|?|
|show "clipboard" contents (copy paste) - would we omit this in our own file browser? |?|
|drag and drop (makes more sense after tree view)|?|
|hide/show owner/mode columns|?|
|detail view of file metadata (needs more design/requirements first) |?|

Defects to fix now

|Feature|Cost (hrs)|
|:-------|---:|
|~~select multiple broken~~|0|
|~~arrow keys~~|0|
|new file should warn if you are saving over a preexisting file - or change to touch file?|?|
|upload robustness (i don't know how to estimate this) |?|

Features too expensive to consider adding to Cloud Commander

|Feature|Cost (hrs)|
|:-------|---:|
|embed/file picker mode (select a file or directory) |?|


### Cost of building a new one from scratch

Steps to implement

Adding new features


### Benefits of rolling our own in the future

1. We can start by using the cloudcommander backend to save time
2. We can provide our own backend in the future that gives more information for each file, that can be optimized for our needs
3. We get the alternate striped rows for free because we would start with datatables or use an actual table

### Proposal

We finish with these features using Cloud Commander and call it 1.0:

We build 2.0 using our own code from scratch in Ruby or Node/CSS/JavaScript after a clear design:

