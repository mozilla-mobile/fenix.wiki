Removing strings manually could cause crashes in **Beta** and **Release** versions 💥 , as the removed strings could be [uplifted to release branches](https://github.com/mozilla-mobile/fenix/pull/20364) by mistake, where strings are still needed. For this reason, we need an special process to remove them.

Strings should be around at least 3 Firefox releases, until we can remove them from our code base, for example,
if you remove a feature in **Firefox Nightly 93**, the same feature is still in use in **Firefox Beta 92** and **Firefox (stable) 91**, that means the feature will completely go way when version 93 becomes stable version on **Firefox 93** ,and Nightly becomes 96, them strings could be remove safely.

To keep us safe when you want to remove strings from nightly: 

1. Add these attribute to the target strings `moz:removedIn="<<ACTUAL_NIGHTLY_VERSION>>"` and `tools:ignore="UnusedResources"`, where the nightly version is 93.

```xml   
    <string name="onboarding_close" moz:removedIn="93" tools:ignore="UnusedResources">Close</string>
```
Example PR https://github.com/mozilla-mobile/fenix/pull/20980.

We are going to add some automatization to delete the strings that have the `moz:removedIn` attributes where a full cycle has happen (3 releases versions from the actual release version).
