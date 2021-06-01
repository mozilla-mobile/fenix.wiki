1. Create branch name with the format `releases_v[version]` (for example: `releases_v87.0.0`).
2. Pin the Android Components version to the final release version with the format `[version].0.0`. For example:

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
3. Update the `version.txt` to the new Fenix release version in the `releases_v[version]` branch.
4. In the GitHub UI, create a branch on the upstream with the format `releases_v[version]`.
5. Push the `releases_v[version]` branch as a PR with the commit message "Set version to [version]" and commit into the upstream `releases_v[version]` branch. 
6. Create a new [milestone](https://github.com/mozilla-mobile/fenix/milestones) for the next release and close the existing milestone.
7. In a new branch, update the `version.txt` to the next Fenix beta release version. This should be the `[version + 1]`. For example, if the release cut was for `90`, we're looking to prepare the latest nightly for `91`. See https://github.com/mozilla-mobile/fenix/pull/19749 for an example.
8. Land the updated `version.txt` into `master`. 

References:
- https://github.com/mozilla-mobile/fenix/tree/releases_v90.0.0
- https://github.com/mozilla-mobile/fenix/pull/19747
