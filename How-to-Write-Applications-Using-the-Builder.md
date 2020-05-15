# Introduction
The application builder is distributed with the rest of the operating system source files. The main directory of this tool is `apps`. This directory resides inside the common Neutron directory and looks like this:\
![](https://i.imgur.com/QLRCGF7.png)\
`build-app.py` is the application builder itself. The `nlib` directory contains the `nlib` library that you should probably use (see also: [[nlib reference]]). It's a standard library that amongst other things provides convenient access to system calls. The rest of the directories contain applications. For example, `init` in this case contains the default initializer (just like something like `init.d` in Linux).

# Application directory structure
There is a file named `app.json` at its root. This file describes the application and has the following structure:\
![](https://i.imgur.com/0QhIax3.png)\
_(please note that the short name defined in this file should match the application directory name)_\
Application directory also contains four other directories: `src` (this is where all your source files reside), `res` (currently unused, will be used for resources in future), `build` (the output files) and `.tmp` (don't worry about this one, it's being managed by the builder).

# What does the builder do?
It runs `gcc` with multiple options for each file in the `src` directory. It also converts that application description JSON file to a C header with these definitions: `short-name` -> `__APP_SHORT_NAME`, `name` -> `__APP_NAME`, `version` -> `__APP_VERSION`, `desc` -> `__APP_DESC`. It specifies this header and the `nlib` header as the include path, too. Finally, it links everything using `ld` to `build/app.elf` and copies this final file over to the application parent's parent's `initrd` directory as `<app_short_name>.elf`. This means that whenever an app gets built, it gets copied to Neutron's INITRD.

# Running the builder
Switch to the `apps` directory and run the `python3 build-app.py <app_short_name>` command.