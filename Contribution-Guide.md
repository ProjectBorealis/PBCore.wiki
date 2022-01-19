# Source Control Icons

Here are the different icons that can appear in the Content Browser in regards to source control:

* ![Modified](https://srombauts.github.io/UE4GitPlugin/Screenshots/Icons/Modified.png) This means the asset has been checked out and modified by you. 
* ![Marked for add](https://srombauts.github.io/UE4GitPlugin/Screenshots/Icons/Added.png) This means the asset will be added to the repo when you push changes.
* ![New](https://srombauts.github.io/UE4GitPlugin/Screenshots/Icons/New.png) This means the asset is new and has not yet been marked to be added.
* ![Renamed](https://srombauts.github.io/UE4GitPlugin/Screenshots/Icons/Renamed.png) This means the asset was renamed and the rename will be tracked when you push changes.
* ![Unchanged](https://srombauts.github.io/UE4GitPlugin/Screenshots/Icons/Unchanged.png) This means the asset is exactly how it is on the repo.
* **Exclamation mark** - Your local copy of this asset is outdated and you need to pull.

Finally, there is the blue checkmark with a lock icon for when something is checked out and locked by another user.

![Checked out by another user](https://docs.unrealengine.com/Images/Engine/UI/SourceControl/CheckedOut.jpg)

This means the asset has been checked out and locked by another user. You cannot make changes to these assets. You may ask in `#tech-support` if it is critical that you modify the asset, and the person who has locked it can unlock it. If the person is unresponsive or cannot unlock the file, you may use the unlock workflow to force it.

# Git source control plugin docs

There is a Git source control plugin [overview video](https://youtu.be/rRhPl9vL58Q) available if you'd like a quick review of its features. It also has [a website](https://srombauts.github.io/UE4GitPlugin/) and [Unreal Engine wiki entry](https://wiki.unrealengine.com/index.php?title=Git_source_control_(Tutorial)).

# Source Control workflow

## Updating branch

Double click the `UpdateProject.bat` file in the `REDACTED` folder. This will launch PBSync tool & update your project to the latest, and then launch the project.

## Working in the Unreal Editor

![need check-out](images/NeedCheckout.png)

![Check Out Assets](images/CheckoutAssets.png)

For any asset that you want to modify, you'll have to check it out first, so that you prevent other people from editing it and so that it becomes editable on your system. Unreal Engine 4 will automatically prompt you to check out assets when you modify them.

![Submit to Source Control](images/SubmitSourceControl.png)

Once you have finished your work, check in assets by clicking the Source Control button in the toolbar, and then clicking Submit to Source Control.

![Submit Files](images/SubmitFiles.png)

Fill in a description of your changes for the changelist, and then push your changes in the Source Control toolbar menu so they get uploaded to the remote git repo.

# Next steps

Congrats! You're now ready to contribute to Project Borealis! If you still need help, check out the wiki homepage for instructions.

**If anything went wrong, check out the [troubleshooting instructions](troubleshooting).**
