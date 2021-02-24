1. Create branch name with the format `releases_v[version]` (for example: `releases_v87.0.0`).
2. Pin the Android Components version to the final release version. For example:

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
4. Update the `version.txt` to the new Fenix release version.
3. Push the branch upstream: `git push upstream HEAD`
    - From there, the build automation will recognize the protected branch name and trigger the necessary build tasks.
5. Create a new [milestone](https://github.com/mozilla-mobile/fenix/milestones) for the next release.

