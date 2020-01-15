# Release procedure

For a sample version as **0.41.3**, each of the numbers denote:

* 0 -> Public release version
* 41 -> Major release version
* 3 -> Minor release version

## Minor Versions

The `master` branch will be regularly updated by programmers from their code
branches, and `promoted` will be frequently merged into `master` with no specific schedule by programming team leads. After end of two weeks, `master` branch will get a minor version release, and the changelog will be reflected into `promoted` branch.

## Major Versions

After `promoted` branch gets its minimum two minor version releases, it will also get a major version release, and the changelog will be reflected into `stable` branch after QA process by programming & creative team leads. Internal playable builds will follow these version updates.

## Public Release Versions

The `release` branch will be updated after minimum two major version releases, with code and engine updates from `stable`, after an approval for enhanced stability and quality by the programming & creative team leads. Public playable builds will follow these version updates.