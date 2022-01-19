The Project Borealis UE4 project requires some tools and software to be installed before you get to work.

# Unreal Engine 4

Project Borealis uses our own custom UE4 version based on `4.27`, so you will not be using anything from the Epic Games Launcher.

# OS

As the OS in your development environment, we require using Windows 10.

# Git essentials

We use Git for source control, so you will have to install it. 

**Make sure you reinstall everything listed here even if you have it already, to ensure proper configuration and that you're up to date.**

## Installing Git

Don't just spam next through the installer! Here's the installation instructions for Git, with pages where you have to select different options labeled in the steps.

1) Download and run the Git installer from [GitHub](https://github.com/microsoft/git/releases) (under Assets, run `Git-2.xx.x.vfs.0.0-64-bit.exe`).

![Select Components window](images/components.png)

2) **Select Components**: 

Required options:

- [ ] Git LFS **(unchecked)**
- [ ] Check daily for Git for Windows updates **(unchecked)**

![Default Editor window](images/editor.png)

3) **Default Editor**: Recommended option: Use the Nano editor by default, but if you have another editor like Notepad++ that you prefer, please select that.

4) Use the default option for the remaining windows/prompts. 

5) Download and install the latest version of Git LFS [from GitHub](https://git-lfs.github.com/). Do **NOT** run `git-lfs install`.

6) Install the [latest gcmcore-win-x86.exe](https://github.com/GitCredentialManager/git-credential-manager/releases) of Git Credential Manager.

# Additional prerequisites for programmers

Follow the instructions in [IDE set up](https://github.com/ProjectBorealisTeam/pb/wiki/programmer-guide#ide-set-up).

# Next steps

Now that you have the project prerequisites, it's time to [get started](repository-instructions) with the repo.
