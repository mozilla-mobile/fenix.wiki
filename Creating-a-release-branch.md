This is instructions for preparing a release branch for Fenix Beta release. For reference, the AC release checklist can be found at https://mozac.org/contributing/release-checklist. 
Instead of updating the AC version manually, you could also wait for automation to update the [ac version](https://github.com/mozilla-mobile/fenix/actions/workflows/update-ac.yml).

### Creating a new Beta release branch

1. Create a branch name with the format `releases_v[beta_version].0.0` (for example: `releases_v87.0.0`) off of the `main` branch using the GitHub UI. `[beta_version]` should follow the Firefox Beta release number. See [Firefox Release Calendar](https://wiki.mozilla.org/Release_Management/Calendar).
2. Create a pull request with the following commit format `Set version to [beta_version].0.0` targeting the `releases_v[beta_version].0.0` branch to pin the Android Components `VERSION` to `[beta_version].0.0`.

    ```diff
    diff --git a/buildSrc/src/main/java/AndroidComponents.kt b/buildSrc/src/main/java/AndroidComponents.kt
    index 1f3e0dba90..1cfef784e4 100644
    --- a/buildSrc/src/main/java/AndroidComponents.kt
    +++ b/buildSrc/src/main/java/AndroidComponents.kt
    @@ -3,5 +3,5 @@
      * file, You can obtain one at http://mozilla.org/MPL/2.0/. */

     object AndroidComponents {
    -    const val VERSION = "73.0.20210223143117"
    +    const val VERSION = "73.0.0"
     }

    ```
    
3. Update the `version.txt` to the new Fenix Beta release version `[beta_version].0.0-beta.1` in the `releases_v[beta_version].0.0` branch. The version might already be correct from bumping the Nightly release version process. So, verify that the version is set correctly.
4. Create a new [milestone](https://github.com/mozilla-mobile/fenix/milestones) for the next release and close the existing milestone. Bump all the remaining open issues in the closed milestone to the next release or remove the tagged milestone depending on what is appropriate.
5. Announce the new `releases_v[beta_version].0.0`` branch on Slack in #releaseduty-mobile.

See https://github.com/mozilla-mobile/fenix/pull/22739 for an example.

Automation should take over after you land your PR into the upstream `releases_v[beta_version].0.0` branch. You can verify by clicking on the branch in the UI, and looking for the green/yellow dot that will list links to the running build tasks.

<img width="399" alt="Screen Shot 2021-06-01 at 12 45 10 PM" src="https://user-images.githubusercontent.com/1190888/120370929-2cce1480-c2e3-11eb-8541-ca1b1f02c1ab.png">

### Setting up new Nightly builds

We need to also update `version.txt` for the `main` branch in order to prepare beta versions of our Nightly release.

1. In the `main` branch, update the `version.txt` to the next Fenix Nightly release version in a new PR. This should be the `[nightly_version].0.0-beta.1`.
2. Land the updated `version.txt` into `main` with a review from someone from relman (#releaseduty-mobile).

See https://github.com/mozilla-mobile/fenix/pull/23640 for an example.

### Remove removed strings

Now that we made the Beta cut, we can remove all the unused strings marked moz:removedIn <= `[release_version subtract 1]`. `[release_version]` should follow the Firefox Release number. See [Firefox Release Calendar](https://wiki.mozilla.org/Release_Management/Calendar) for the current Release version.

1. File a GitHub issue named "Remove all unused strings marked moz:removedIn <= `[release_version subtract 1]`".
2. Search and remove all strings marked `moz:removedIn="[release_version subtract 1]"`.
3. Put up a pull request. 

### Ask for Help

If you run into any problems, please ask any questions on Slack in #releaseduty-mobile.

References:
- https://github.com/mozilla-mobile/fenix/tree/releases_v90.0.0
- https://github.com/mozilla-mobile/fenix/pull/19747
