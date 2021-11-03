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