# Project Borealis Build Pipeline

Our new build pipeline is powered by GitHub Actions.

# Action Repos

## Unreal Engine

This project's purpose is delivering custom engine builds with a pre-defined schedule.

### What Are the Defined Build Configurations?

Our build configurations currently consists of Win64 & Linux builds seperately.

### How the Pipeline Works?

1.  Synchronize our current active branch with changes from upstream branch of Epic, and push automated merge commit.
2.  Fetch 3rd Party dependencies and required binary files with Epic's GitDependencies tool.
3.  Generate VS solution, check if it's getting generated without any problem
4.  Execute Installed Build BuildGraph command, and wait until this long build job finishes, which also packages and submits to GCS.

#### What's the Schedule?

This pipeline is triggered per week, on the Friday nights when Epic finishes their weekly work on the engine source code.

## Project Borealis

This project's purpose is reducing workload of programming team by automating as much as possible number of jobs.

### How does the Build Pipeline Work?

This build configuration is one of the vital parts for future of our development. It does a regular build check, and additional C++ static code analysis powered by Jetbrains's Resharper InspectCode tool. With each commit on the repository, this build will be triggered, and run the steps defined below

This build configuration also includes pull requests.

### How the Automated Merge Pipelines Work?

The purpose of this build configuration is automating synchronization between main branches, and doing proper versioning with proper changelogs.

This synchronization process is dictated by our [[Release Procedure]].

##### main -> promoted Merge

This pipeline works with the schedule explained in our release procedure wiki page. If any kind of conflict happens, they will be resolved manually by programming team leads. After end of the merge, a tag with minor version update will be created, and the automatically generated changelog from merge messages will be pushed into Discord #release-notes channel & Discourse automatically with help of their APIs.

##### promoted -> stable Merge

This pipeline works with the schedule explained in our release procedure wiki page. If any kind of conflict happens, they will be resolved manually by programming team leads. After end of the merge, a tag with major version update will be created, and the automatically generated changelog from merge messages will be pushed into Discord #release-notes channel & Discourse automatically with help of their APIs. 

##### stable -> release Merge

This pipeline works with the schedule explained in our release procedure wiki page. If any kind of conflict happens, they will be resolved manually by programming team leads. After end of the merge, a tag with release version update will be created, and the automatically generated changelog from merge messages will be pushed into Discord #release-notes channel & Discourse automatically with help of their APIs. 

After this merge & version release, Actions will trigger a playable public game build job, tagged with the same release version in the repository.

##### promoted -> main Merge

With not having a place on versioning procedure, purpose of this automated merge is keeping the versioning pipeline updated with changes from creative team. There won't be any scheduling for this job, and will be manually triggered when programming team needs new additions in `promoted` branch.

##### main -> trunk Merge

This merge pipeline is used to update the trunk branch with the latest changes coming into main, through a promoted merge or feature branch merges.

### How does the Automated Doxygen Documentation Work?

This pipeline's purpose is generating a public API documentation to be used as a reference while programming.

This generates documentation on every `promoted` code change.

### How does the Playable Build Pipeline Work?

This pipeline is triggered after a merge to `stable`, and uses PBSync to interact with Dispatch, the command line interface for the Discord store, uploading a DRM protected build to Discord.

For internal playable builds, this is triggered after a change to `promoted`,
to continously test art changes and reflect the current state of the game build
to the entire team.
