# Concept 1: Config Packages

All configuration must be in config packages. A package means a set of configuration, with a specified order, to do a config task. You should split multiple non-related configs into different packages. Some examples:

## Example: Install ssh, configure it, then start the service

The task requires three steps, and are all related, which should be done by order. First, ask the system to install ssh, then configure, and finally start the service. Any failures should stop the whole process. 
Thus, your package should include:

1. A script to install ssh

2. A patch to set `sshd_config`

3. A script (or post exec hook) to start the service.

## Example: Install ssh, i3 and Chromium

This task has three steps, but they are not related to each other, for the installation can be done in any order, and a previous failure will not affect the following ones. In this case, you should create three separate packages, each contains a script to install the required application.

# Concept 2: Directory Structure

Each package is a directory. Because everything on Linux is a file, the directory is the exact mapping (overlay) of the real system. All operations are based on files. The root of the package is the root of the target system. For example, you have a file to be created at `/etc/foo/bar`, your package should has the following structure:

```
.
└── etc
    └── foo
        ├── 01-bar
        └── 01-bar.ini
```

# Concept 3: Items

As we had just talked, all operations are based on files. Each **target file** is an **item**. Also, there should be an `ini` related to the item, which we will talk later. You will see the term `item` frequently throughout the project. 

Items should have the name of `XX-xxxxx`, which `XX` is the order, range from 00 to 99. Smaller ones will be executed earlier with the same directory. Orders between directories are based on alphabets. 

Items are executed consequently.

# Concept 4: INI does

In fact, Confman will look for `.ini` files rather than items, but it is important to keep in mind that `ini` files are the companions of real items. INI files store the critical information about the items, which include action, hooks, arguments, and more.

The name of INI files must be exactly `<Name of item>.ini`, and should be placed in the same folder.

# Concept 5: Stages

Each item is executed in five stages consequently:

1. **Verify**: Administrator defined logic of checking the conditions of the system. This does not involve environment checking (i.e. checking whether the system **can** run the item). Instead, it checks whether the system **is allowed** to run the item. This is supposed to be a dry run and is not supposed to make changes to system.
2. **Check**: Item + administrator defined logic of making sure the system has the ability to run the item. This is a dry run and will not make changes to your system.
3. **Pre-exec hook**: Administrator + item defined logic of preparing the environment for execution. **Will make changes to your system.**
4. **Run**: Item defined logic. The actual execution. Will make changes to your system.
5. **Post-exec hook**: Administrator + item defined logic of doing cleanups after execution. **Will make changes to your system.**

The failure of verify will skip the item and **following items will still be executed**, and the overall result is success.

The failure of any other items will lead to the **termination of all following stages and items**, and the overall result is failure. This is because we assume each items in a package is related, and must be executed consequently.

## Example: Install software for Ubuntu systems if needed.

In this case, the five stages would be:

1. Verify: Check whether the system is Ubuntu.
2. Check: Check if the software exists. If so, abort the item.
3. Pre-exec hook: Stop some related processes.
4. Run: Install the software.
5. Post-exec hook: Do some cleanups, or start some services.

# Concept 6: Runner

Each item is executed by a runner. The runners runs their stages of `check`, `pre-exec hook` (if any), `run` and `post-exec hook` (if any).

There are builtin runners, which may satisfy most cases. You can also specify external runners.