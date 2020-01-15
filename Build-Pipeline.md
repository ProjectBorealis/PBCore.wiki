## Engine Build Pipeline

### How does the Pipeline Work?

1.  Synchronize our current active branch with changes from upstream branch of Epic, and push automated merge commit.
2.  Fetch 3rd Party dependencies and required binary files with Epic's GitDependencies tool.
3.  Generate visual studio solution, check if it's getting generated without any problem
4.  Execute Automation Tool build command, and wait until this long build job finishes.
5.  Do required file transfers into installed engine folder (Derived Data Cache & custom git-lfs.exe)
6.  Create artifacts from the installed engine folder
7.  Upload these artifacts, and clean-up the workspace.

#### What's Next?

After pipeline is succeeded, it automatically triggers an engine version update job in Project Borealis pipeline, and sends status of the build into GitHub to show them on web UI. 

If it does not succeed, it will need immediate action by programming team leads to be fixed & relaunched.

#### What's the Schedule?

This pipeline is triggered per week, on the Friday nights when Epic finishes their weekly work on the engine source code.


## Project Borealis Build pipeline

This project's purpose is reducing workload of programming team by automating as much as possible number of jobs. Automated commits are made by our new GitHub bot.

### What Are the Defined Build Configurations?

This project currently consists of Commit Status & Static Analysis check, automated version releases, documentation generation by doxygen and automatic engine version update configurations.

### How the Commit Status Check Pipeline Works?

This build configuration is one of the vital parts for future of our development. It does a regular build check, and additional C++ static code analysis powered by Jetbrains's Resharper InspectCode tool. With each commit on the repository, this build will be triggered, and run the steps defined below:

1.  Get latest PBSync tool, and latest .uproject file to be able to build with latest engine version (If your branch is outdated, it's likely to fail the build because of the old engine version, that's a good opportunity for us to keep each code branch updated by failing builds on those branches)
2.  Download custom engine updates if any exists.
3.  Generate project files, and fail if the step fails to generate those files.
4.  Build the solution file with MSBuild & Clang.
5.  If build passes, launch InspectCode tool to start static code analysis on the source code.
6.  Process the output of static code analysis (We had to prune some of warnings because of different coding style of Unreal Engine), and output results to the console. Also create a text file artifact from this output file, and add it as new HTML custom tab into build page (as reference).

In current setup, each branch has 60 seconds of *quiet time*, which means after each commit Team City will wait for 60 seconds before starting the job. If another commit goes into same branch in this 60 seconds, this job on hold will be removed from queue, and the new one with latest commit will be added.

This build configuration also includes pull requests.

##### What's Next?

If build succeeds or fails, Team City will notify the git repository about result of the build, and result will be shown near the commit in the GitHub web UI.

If a branch or pull request fails the build pipeline or static analysis, it won't be merged into `master` until related problems are solved by the branch owner.

### How does the Automated Merge Pipelines Work?

This synchronization process is dictated by our [[Release Procedure]].

##### master -> promoted Merge

This pipeline works with the schedule explained in our release procedure wiki page. If any kind of conflict happens, they will be resolved manually by programming team leads. After end of the merge, a tag with minor version update will be created, and the automatically generated changelog from merge messages will be pushed into Discord #changelog channel automatically with help of their APIs.

##### promoted -> stable Merge

This pipeline works with the schedule explained in our release procedure wiki page. If any kind of conflict happens, they will be resolved manually by programming team leads. After end of the merge, a tag with major version update will be created, and the automatically generated changelog from merge messages will be pushed into Discord #changelog channel automatically with help of their APIs. 

After this merge & version release, Team City will trigger a playable internal game build job, tagged with the same release version in the repository.

##### stable -> release Merge

This pipeline works with the schedule explained in our release procedure wiki page. If any kind of conflict happens, they will be resolved manually by programming team leads. After end of the merge, a tag with release version update will be created, and the automatically generated changelog from merge messages will be pushed into Discord #changelog channel & Discourse automatically with help of their APIs. 

After this merge & version release, Team City will trigger a playable public game build job, tagged with the same release version in the repository.

##### promoted -> master Merge

With not having a place on versioning procedure, purpose of this automated merge is keeping the versioning pipeline updated with changes from creative team. There won't be any scheduling for this job, and will be manually triggered when programming team needs new additions in `promoted` branch.

### How the Automated Doxygen Documentation Works?

This pipeline's purpose is generating a public API documentation to be used as a reference while programming, and forcing programmers to document their code frequently.

1.  Call doxygen tool on project's source folder, and generate HTML files.
2.  Print warnings about undocumented properties into the console
3.  Create an artifact from HTML files, share it on the custom Doxygen HTML tab on project page.

![A sample page from our recent Doxygen documentation](https://i.imgur.com/AkGvSGl.jpg)

##### What's Next?

If doxygen prints warnings about undocumented properties, pipeline will fail. This build configuration will stay as seperated until we fully documentate our current codebase, then it will be part of Commit Status check pipeline.

##### What's the Schedule?

This pipeline is triggered per week.

### How the Automated Engine Version Update Works?

This pipeline is only triggered by a successful Unreal Engine custom build pipeline per week. After this mentioned pipeline succeeds, the engine association in the .uproject file for `master` branch will be updated with this new engine version. Version parsing & updating is currently done by our PBSync tool.
