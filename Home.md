## OSC Specific Installation

Log in as `wiag` user

```
$ cd ~wiag/ood_portals/ondemand/sys
$ git clone git@github.com:OSC/ood-fileexplorer.git files
$ git checkout v1.2.0 # or whatever the lastest release tag is
$ touch .env
```

Rename the `.env.example` file to `.env` and modify paths for the following environment variables with appropriate values.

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

## OSC Deployment directions - updating a deployed instance

When updating a deployed instance of the file explorer - you will have already check out a tag:

```
$ cd /nfs/01/wiag/PZS0645/ood/apps/sys/files
$ git fetch
$ git checkout v1.2.0 # checkout lastest tag
$ rm -rf node_modules
$ scl enable nodejs010 -- npm install
$ touch tmp/restart.txt
```


## Development notes

### Updating after modifications to OSC/cloudcmd dependency

After updates to OSC/cloudcmd are made, tag a release version to OSC/cloudcmd (tag off of the `osc-5.3.1` branch in the format `v5.3.1-osc.25` where `25` is replaced with a number representing the latest version).

Then `git checkout` the latest commit of the ood-fileexplorer master and update it to use the latest version:

```bash
rm npm-shrinkwrap.json # remove the old shrinkwrap file that locks the dependency versions
npm install # install current versions being used
npm install git://github.com/OSC/cloudcmd#v5.3.1-osc.20 --save # install the version you want
npm shrinkwrap # re-write the npm shrinkwrap file
```

Both the `npm-shrinkwrap.json` and the `package.json` files should be updated. Commit those to `ood-fileexplorer`, then add a new release tag to `ood-fileexplorer`.
