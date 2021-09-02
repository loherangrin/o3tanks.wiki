# Get started

Thank you for your interest in **O3Tanks**! This page will provide you step-by-step instructions to install the tool and to manage your first O3DE project. Let's get started!

## 1. Introduction

Before starting, let's see what is O3Tanks and why it can simplify your workflow to develop games. If you already know it, you can skip to the [next chapter](#2-install-o3tanks).

O3DE (Open 3D Engine) is a multi-platform 3D engine to build AAA games and high-fidelity simulations. Based on a modular architecture, it can be integrated into projects in several ways (e.g. engine-centric vs project-centric workflows). Moreover, thanks to its open source nature, the engine can be forked, customized and remixed as you want!

All these possibilities imply that a simple version number such as *x.y.z* may not be enough to track which O3DE-derived engine a project depends on. A first attempt could be to add the engine as a sub-module of the project repository. But the more projects share the same engine, the more space is required on your machine to clone and build the same code. And it could get worse: if a project requires a specific patch to the engine, you need to create another copy for *that* patched engine only, mantaining any additional instruction to apply or use the patch.

O3Tanks tries to address all of these issues. As a version manager, it allows to install multiple versions of the engine, downloading and building the source code automatically. When you create / edit an O3DE project, O3Tanks saves a textual reference to the required engine into the project directory, so that its can be stored in the project repository and be re-used every time that the project is used. In fact, O3Tanks will check automatically if you have already installed the required engine version and, if not, it will suggest you how to do.

But there is more: most of O3Tanks logics are running inside *containers*, which are isolated execution instances (see [Docker overview](https://docs.docker.com/get-started/overview) for more details). This architecture minimizes dependencies with your machine, easing the creation of portable development environments for your team or its addition into your CI/CD pipeline to automate development actions (e.g. building, testing).

## 2. Install O3Tanks

Before continuing, verify you meet the following system requirements:
- Linux-based operating system with a POSIX-compliant shell.
- Docker Engine 19.03 (or greater), both root and rootless mode are supported. See [official documentation](https://docs.docker.com/get-docker/) for installation details.
- If you have a NVIDIA GPU, proprietary drivers and NVIDIA Container Toolkit are required to open graphics runtimes (e.g. editor). See [official documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) for installation details.

Open a new shell session (terminal) and clone this repository into a directory of your choice:
```
git clone https://github.com/loherangrin/o3tanks.git --branch stable <YOUR_O3TANKS_DIR>
```
> **Note**: Use the the `main` branch instead of `stable` to try out the latest features.

Register `o3tanks` globally creating a symbolic link in a valid `$PATH` location. This way you can call O3Tanks from any location, like any other system command:
```
sudo ln -s <YOUR_O3TANKS_DIR>/o3tanks.sh /usr/local/bin/o3tanks
```

## 3. Install an O3DE version

Add a new O3DE version using `install` command. In this case, you will download the latest version of the engine source code from the official repository:
```
o3tanks install development
```

Since this is the first time, O3Tanks will build the container images that are needed for its execution (`builder`, `cli`, `updater`). This process may take several minutes, but it is required only once.

When the images are ready, the engine installation is resumed. The source code is downloaded and built automatically with `profile` configuration. A confirmation message will be shown when the installation is completed.

> **Note**: Engine files are stored inside *volumes*, which are mounted automatically when a container starts. Since it may run as a different user than the one on your host machine, O3Tanks tries to adjust volumes permissions accordingly. If it isn't running with privileged grants (`root`), it will show you a list of commands to be launched manually.

You can verify that the engine version is installed correctly showing its details with `list` command:
```
o3tanks list
```

## 4. Initialize a new project

You are ready for your first O3DE project. Create a new empty directory and enter in it:
```
mkdir <YOUR_WORKSPACE_DIR>/my_project
cd <YOUR_WORKSPACE_DIR>/my_project
```

Then, initialize the project using `init` command. You must supply the engine version to bind and, if you want, an alternative name for the project. This may be useful if you are using different naming conventions between the project source code and your filesystem (in this example, `snake_case` is used for the filesystem and `CamelCase` for the project code). If not provided, the directory name will be used by default:
```
o3tanks init --engine development --as MyProject
```

## 5. Develop the project

You need to open the editor to start developing the O3DE project. Use the `open` command (requires v0.2.0 or greater):
```
o3tanks open
```

How to use O3DE is out-of-scope for this guide. Please refer to the [official documentation](https://o3de.org/docs/user-guide/) for more details about the editor.

## 6. Run the project

To try out your project, you need to compile the source code first. Use the `build` command, specifying which runtime you want to create:
- `client` - Standard application (requires v0.2.0 or greater).
- `server` - Dedicated application without audio and rendering capabilities. It is mean for multiplayer servers.

You can also select the optimization level to be used:
- `debug` - No optimizations and debug symbols.
- `profile` - Non-aggressive optimizations and debug symbols.
- `release` - Non-aggressive optimizations and no debug symbols.
If not provided, `profile` will be used by default.
```
o3tanks build --config debug server
```

When the operation is completed, you can use `run` command to execute the built binary: 
```
o3tanks run --config debug server
```
> **Note**: At the first run, O3Tanks will build the remaining container image (`runner`). This process may take several minutes, but it is required only once.

## 7. Review the bound engine version

Note that the previous commands doesn't require to provide the engine version. In fact, at the project initialization time, O3Tanks creates an hidden directory `.o3tanks` in the project root where it stores the bind with the chosen engine version.

You can review this value using `settings` command to display all the settings that are related to the current project:
```
o3tanks settings
```

If you want to bind the project to another engine version, you can edit its settings to point to the new one:
```
o3tanks settings --clear engine.id
o3tanks settings engine.repository http://localhost/my_custom_engine.git
o3tanks settings engine.branch main
```

When you launch again a command on the project, O3Tanks will verify if the new engine version exists and will suggest you to install it using a new name:
```
o3tanks run server

  The engine for this project is not installed, but it is available at:
  http://localhost/my_custom_engine.git#main

  Do you want to install it? [y/n]
```

## 8. Update an O3DE version

O3DE is under development and new changes are released frequently, so your local copy may soon become out-of-date. 

You can check if there are new updates using `refresh` command. Please provide the engine version as argument, in this example `development`:
```
o3tanks refresh development
```

If there is at least one update, you can apply it using the `upgrade` command. It will download all new changes from the repository where the engine version was cloned from and it rebuild all the related images automatically. The operation may take several minutes:
```
o3tanks upgrade development
```

## 9. Update O3Tanks

O3Tanks is under development too! There are many new features to be released in the next months, so to be sure not to miss them you can check regularly using `refresh` command with the special keyword `self`:
```
o3tanks refresh self
```

When an update is available, you can apply it using `upgrade` command with the special keyword `self`:
```
o3tanks upgrade self
```
> **Note**: Images need to be re-built after each upgrade. This operation is delayed to the next O3Tanks execution. If you want to force it immediately, try to run a view-only command such as `list` or `settings`.

## 10. What's next?

This is only a quick tour through the main features of O3Tanks. You can go deeper reading:
- [Overview](./overview) - Describe O3Tanks architecture and how it works under the hood.
- [Cookbook](./cookbook) - Instructions to use O3Tanks in several common scenarios.
- [CLI reference](./reference-cli) - Describe all available commands and their options.
- [Contributing Guidelines](../blob/main/CONTRIBUTING.md) - How you can contribute to this project.