# Cookbook

This page is a collection of O3Tanks commands that you can use in different scenarios. They are grouped by topic and accessed quickly by the following index:

**Engines**

**Built-in gems**
- [activate a built-in gem](#activate-a-built-in-gem)
- [disable a built-in gem](#disable-a-built-in-gem)

**Local gems**
- [create a new local gem](#create-a-new-local-gem)
- [activate a local gem](#activate-a-local-gem)
- [disable a local gem](#disable-a-local-gem)

**Third-party gems**
- [install a third-party gem](#install-a-third-party-gem)
- [activate a third-party gem](#activate-a-third-party-gem)
- [disable a third-party gem](#disable-a-third-party-gem)
- [show installed gems](#show-installed-gems)
- [uninstall a third-party gem](#uninstall-a-third-party-gem)

**Projects**
- [create a new empty project](#create-a-new-empty-project)
- [run a single-player project](#run-a-single-player-project)
- [run a single-player project (from a specific level)](#run-a-single-player-project-from-a-specific-level)
- [run a multiplayer project in a container network](#run-a-multiplayer-project-in-a-container-network)

## Engines

## Built-in gems
Built-in gems are included in the engine source code. They provide the main features of O3DE such as rendering (Atom), input handling, script canvas, etc.

### Activate a built-in gem
```
cd <project_dir>
o3tanks add gem engine/<gem_name>
```
> Project will be rebuilt automatically. Append `--no-rebuild` option to do it later manually

### Disable a built-in gem
```
cd <project_dir>
o3tanks remove gem engine/<gem_name>
```
> Project will be rebuilt automatically. Append `--no-rebuild` option to do it later manually

## Local gems
Local gems are workspaces that you can create anywhere on your filesystem to develop a new gem. They can contain assets, source code or both.

### Create a new local gem
```
mkdir <gem_dir>
cd <gem_dir>
o3tanks init gem --type <gem_type> --as <gem_name>
```
> The new gem will be embedded in a preconfigured workspace to simplify its future release. It contains a sample project (to try and show the gem features), a readme with installation instructions and other boilerplate. Append `--no-project` option if you want to create gem files only.

### Activate a local gem
```
cd <project_dir>
o3tanks add gem <gem_dir>
```
> Project will be rebuilt automatically. Append `--no-rebuild` option to do it later manually

### Disable a local gem
```
cd <project_dir>
o3tanks remove gem <gem_dir>
```
> Project will be rebuilt automatically. Append `--no-rebuild` option to do it later manually

## Third-party gems
Third-party gems are published by other developers (e.g. indie, companies, etc...). They provide advanced features that aren't included in the main release of O3DE and can be downloaded from any external Git repository.

### Install a third-party gem
```
o3tanks install gem https://<gem_repository_url>.git --as <gem_version_name>
```
> If you don't provide the gem version name, it will be calculated automatically from the last part of the repository URL.

### Activate a third-party gem
```
cd <project_dir>
o3tanks add gem <gem_version_name>
```
> Project will be rebuilt automatically. Append `--no-rebuild` option to do it later manually

### Disable a third-party gem
```
cd <project_dir>
o3tanks remove gem <gem_version_name>
```
> Project will be rebuilt automatically. Append `--no-rebuild` option to do it later manually

### Show installed gems
```
o3tanks list
```

### Uninstall a third-party gem
```
o3tanks uninstall gem <gem_version_name>
```

## Projects
A project contains all assets, configurations and source files that define a runnable application in O3DE.

### Create a new empty project
```
mkdir <project_dir>
cd <project_dir>
o3tanks init project --as <project_name>
```
> If you want to activate only the minimum set of required gems, append `--minimal` option at the end of the command.

### Run a single-player project
```
cd <project_dir>
o3tanks build client
o3tanks run client
```

### Run a single-player project (from a specific level)
```
cd <project_dir>
o3tanks build client
o3tanks run client --level <level_name>
```
> `<level_name>` is one of the directory names that you can find inside `<project_dir>/Levels` directory.

### Run a multiplayer project in a container network
> Following steps requires that **containerization mode** is active.

Create a new container network according to your needs (internal only, with internet access, etc.)
```
docker network create <your_options> <network_name>
```
Build all required binaries (only once):
```
cd <project_dir>
o3tanks build tools
o3tanks build client
o3tanks build server
o3tanks build assets
```
Run the server:
```
export O3TANKS_NETWORK=<network_name>
o3tanks run server
```
> You can change the listening port appending `--listen <port>`. If you are using a console file to set the starting behavior, it won't be loaded automatically anymore and you have to append `--console-command exec[server.cfg]` too.

Open a new terminal session for each client:
```
export O3TANKS_NETWORK=<network_name>
o3tanks run client --connect
```