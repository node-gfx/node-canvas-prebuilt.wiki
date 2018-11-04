To build a new release, first create a new GitHub release by creating a tag (e.g. `v2.0.0-alpha.1`) and then use **Draft a new release** and publish a release of the same name. The commit that the tag points to doesn't matter since releases are only for hosting binaries.

Next, CI must have four environment variables set:

| Variable | Description |
| -------- | ----------- |
| `PREBUILD_AUTH` | Set this to a [Personal Access Token](https://github.com/settings/tokens) that has the **repo** permission and everything underneath. `ci/release.js` uses this to have permission to upload tarballs to GitHub. |
| `PREBUILD_CANVAS_VERSION` | This is the version of **canvas** that will be downloaded and built. |
| `PREBUILD_VERSION` | This is the version that the binaries will be **uploaded to on GitHub**. Usually this is the same as `PREBUILD_CANVAS_VERSION`, but having two separate variables allows for extra / test `canvas-prebuilt` releases. |
| `PREBUILD_NODE_VERSIONS` | Space-separated list of nodejs versions to use (e.g. "11 10"). This is specified in an environment variable so we can rebuild old commits with new node versions. Changes to canvas-prebuilt's build system might produce different object code, and changing binaries people are already using can cause problems. |

With these variables set, re-run the latest commit on `master` and the binaries will be automatically uploaded to GitHub. **When the release is done, make sure to delete the environment variables. Otherwise, each time master is pushed to or tagged, CI will keep updating releases**. There isn't a way to turn off auto-building on Travis/AppVeyor without having unwanted side-effects.