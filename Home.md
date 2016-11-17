## OSC Specific Installation

Log in as `wiag` user

```
$ cd ~wiag/ood_portals/ondemand/sys
$ git clone git@github.com:OSC/ood-fileexplorer.git files
$ git checkout v1.2.0 # or whatever the lastest release tag is
$ touch .env
```

Rename the `.env.ondemand` file to `.env` and modify paths for the following environment variables with appropriate values.

```
# The uri path to the ood-fileeditor app (if installed)
OOD_FILE_EDITOR='/pun/sys/file-editor/edit'

# The uri path to the ood-shell app (if installed)
OOD_SHELL='/pun/sys/shell/ssh/default'
```

```
$ scl enable nodejs010 -- npm install
$ mkdir tmp
$ touch tmp/restart.txt
```

A `sudo` user will then need to copy this folder to the production environment.