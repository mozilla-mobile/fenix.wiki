_This document describes our release process. This is our Minimal Viable Process for 1.0 and will change over time to accommodate our different channels._

If you're looking for the Releng Checklist for making each Fenix release, that's [here](https://github.com/mozilla-mobile/fenix/blob/master/.github/ISSUE_TEMPLATE/release_checklist.md).

# Creating a Release in Git

## Creating a new Major Release

To start the release process for a new version of Fenix, a Github Release will need to be created.
The "tag version" is the most important property, since it defines whether the release is for `beta` or `production`. Additionally, the "tag version" is what users see as the Fenix version.

This "tag version" should follow one of the following formats:
* `v1.0.0-beta.1` for beta releases
* `v1.0.0` (or `v1.0.0-rc.1`) for production releases.

**Since creating a Github Release starts the process, the release entry will not have APKs until the build is done. If no APKs are available, this likely means that the build is still in process.**

```
v1.0.0-beta.1
 | | |      |
 | | |      \- the beta version (the same production version may be tested in beta multiple times, which this number represents)
 | | |
 | | \- the patch version
 | |
 | \- the minor version
 |
 \- the major version
```

1. Go to [the Fenix repository](https://github.com/mozilla-mobile/fenix)
2. Click the link near the top of the page to go to "releases"
3. Click the top-right button to "Draft a new release"
4. Enter your tag version
5. TODO: the release title and description only affect Github. What should these values be? One solution is: put the tag version in the release title, put the changelog for the release in the description
6. TODO: should "This is a pre-release" be checked for beta builds? This only affects Github
7. Click to "Publish release"

To follow the release build in Taskcluster:
1. Go to [the Fenix repository](https://github.com/mozilla-mobile/fenix)
2. Click on the "commits" button (underneath "Code" in the top-left)
3. There should be a yellow circle in the top row, right to the right of the "`user` commited `time` ago" text
4. Click on that yellow circle, then click on "Details" for "Taskcluster (release)"
5. You should see the "Task Group" for the build. Once all these are green, then there should be a new APK in the `internal` track for Fenix on the Google Play Store

TODO 
* [ ] Describe how we create a major release branch.
* [x] What is the naming. (described above)
* [x] What are the git operations. (none/described above)
* [ ] Who is responsible. 
* [x] Do we use GitHub releases? (yes, described above)
* [ ] How do we pin dependencies? 
* [ ] What needs to happen on the release branch?

- What happens to strings / l10n

[releng] I don't believe that we handle internationalization yet

## Creating a new Minor Release

TODO Same questions as above ...

[releng] Should be the same as creating a major version, but just with a different tag name.

# Uploading a new release to the Google Play Store

TODO
* [x] Is there a button to push or does this happen upon release creation in git? (automation takes case of this once you've created the Github release)
* [x] Who is responsible for this process? (automation/releng)

# Verifying a Release

Assuming releases are pushed to the `internal` track on the Play Store, how do we install those, who installs those and what are the steps we take to verify that this is a good build to ship?

[releng] You should be able to access the uploaded APK via the Play Store, so long as your user has access to the `internal` track

What things do we want to verify:

- Crash reporting?
- Leanplum?
- Sentry?
- Glean?
- Adjust?
- Included locales?

(For Firefox iOS we had a script that would take the `.IPA` file and look at the actual values injected for API keys and settings - this saved us a couple of times when unexpected values were put in)

# Promoting a release from the `internal` track to the Release track

Who is responsible for promoting a new release from Beta to Release.

# Re-triggering a Nightly
You can retrigger a Nightly if you have the correct Taskcluster scopes from this [hook](https://tools.taskcluster.net/hooks/project-releng/cron-task-mozilla-mobile-fenix%2Fnightly). It will force-trigger a Nightly build (and print out the taskId at the end of its task).
