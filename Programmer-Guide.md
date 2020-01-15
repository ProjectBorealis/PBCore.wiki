# Code style

We generally use [Epic's](https://docs.unrealengine.com/en-us/Programming/Development/CodingStandard) with a few exceptions `[LINK REDACTED]`.

Part of our code style is enforced by our clang format file, so make sure your IDE has support for that.

# Contribution workflow

1. Branch `master` with a branch name of the format `code/feature-or-bug-fix-name`: `git switch -c <branch-name>`
2. `git push` your new branch: `git push`.
3. Create a WIP pull request for your new branch. More info about pull requests below.
4. Code!
5. Add your files using `git add`, or add all files with `git add . --all`.
6. Commit with `git commit -m "<commit message>"`. You can leave off the end quote and press enter for multi-line. Add the end quote at the end of line and enter to finish the commit message.
7. Push your changes with `git push`.
8. When you work on your branch again, make sure to `git fetch && git rebase origin/master` to get the latest main branch changes. Also run ue4versionator to get the latest engine version after you rebase.

## Pull Requests

If you are still working on your branch, please prefix your pull request with `WIP: `. When it is done, remove the WIP status.

## Resolving conflicts

Sometimes when you rebase, there will be conflicts. You can resolve text file conflicts easily, but you'll have to manually checkout LFS files with conflicts and compare them: https://github.blog/2018-11-02-git-lfs-v260/#new-git-lfs-checkout-options

Note that in a rebase, "ours" is the branch you are rebasing onto, and "theirs" is the branch you are replaying. So commonly, "ours" will be `origin/master` and "theirs" will be your branch.

# Commit message format

```
<type>(<scope>): <subject>

[body]

[footer]
```

A commit type is a required prefix on the subject with the following options::

* feat: a new feature
* fix: a bug fix
* opt: optimization
* docs: a change to docs or comments
* style: style changes to the code that do not actually change the result
* refactor: organizational/structural adjustments to code, like renaming a variable
* test: anything to do with tests
* chore: any repo maintenance, build config changes

Commit scope is also a required classifier which describes the system that you changed. It could be, but not limited to, the following:

* weapons
* render
* config
* ai
* infrastructure
* core
etc.

The commit message subject is an imperative, present-tense statement that describes the change in 50 characters or less.

The optional commit message body, like the subject, is imperative and present-tense that is more detailed explanatory text. You should try to wrap your messages to 72 characters per line, because of how git formats things. You may also use a bulleted list as a summary of changes if you don't want to write it in paragraphs.

Finally, the commit footer. This is optional and should be reserved for linking commits to issue tracker issues (ex. Fixes #AT-23), and documenting breaking changes or additional required steps for developers. These warnings should be labeled with "BREAKING CHANGE:"

# IDE set up

We recommend Visual Studio 2019 with at least the following installer settings:

* Game Development with C++ workload
* Unreal Engine Installer
* Nuget Package Manager
* MSBuild
* Windows 10 SDK (latest version)

You may also want the following optional components:

* C++ profiling tools
* IntelliTrace
* IntelliCode

### Clang
We use Clang for formatting and compilation.

The Clang binaries VS ships with by default are outdated and don't have the latest formatting fixes and features, which have resulted in many issues for formatting.

1. Download Windows binaries for Clang here and install (add to system PATH): https://releases.llvm.org/download.html
2. In VS, go to Tools > Options > Text Editor> C/C++ > Formatting > Use custom clang-format.exe file
3. Browse to clang-format.exe (by default at C:\Program Files\LLVM\bin\clang-format.exe)

### Enable Visual Studio IntelliCode

You can get AI assistance while you code to improve productivity and code quality! You can install IntelliCode from the Visual Studio [Marketplace](https://marketplace.visualstudio.com/items?itemName=VisualStudioExptTeam.VSIntelliCode)

We also recommend Resharper C++ or VisualAssistX.

### Generate the solution file

1. Right click on the `ProjectBorealis.uproject` file in your `pb` repo folder.
2. Click Generate Visual Studio project files
3. When launching the solution for the first time, you may be prompted to upgrade your SDK and compiler versions. Select latest installed Windows 10 SDK and compiler in your system.

You must regenerate the solution file every time the engine updates. You also may have to regenerate it if other programmers remove or create source files.

### Enable Unreal Engine 4 VS settings
If you haven't already done so, you can set up VS extension for UE4 by following these guides if you wish:

https://docs.unrealengine.com/en-us/Programming/Development/VisualStudioSetup

https://docs.unrealengine.com/en-us/Programming/Development/VisualStudioSetup/UnrealVS

### Linux Cross Compilation support
If you need to compile Linux binaries on Windows, you will have to set up cross compilation. That's not a requirement at the moment. https://docs.unrealengine.com/en-us/Platforms/Linux/GettingStarted

### Unreal Live Coding (Currently Unavailable)

*You can now change C++ in real time while the game is running. Just enable live coding and press Ctrl+Alt+F11 at any time, even when the game is running to recompile.*

*Live coding currently does not support code structure updates (header file additions/removals).*

### RenderDoc
If you want to debug graphics, download RenderDoc, which our project has integrated support for: https://renderdoc.org/builds