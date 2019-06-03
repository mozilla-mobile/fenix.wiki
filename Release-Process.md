_This document describes our release process._

# Creating a Release in Git

## Creating a new Major Release

TODO Describe how we create a major release branch. What is the naming. What are the git operations. Who is responsible. Do we use GitHub releases? How do we pin dependencies? What needs to happen on the release branch?

- What happens to strings / l10n

## Creating a new Minor Release

TODO Same questions as above ...

# Uploading a new release to the Google Play Store

- Is there a button to push or does this happen upon release creation in git?
- Who is responsible for this process?

# Verifying a Release

Assuming releases are pushed to the beta track on the Play Store, how do we install those, who installs those and what are the steps we take to verify that this is a good build to ship?

(Note we just use the beta track as a buffer - this is not a "Beta Channel")

What things do we want to verify:

- Crash reporting?
- Leanplum?
- Sentry?
- Glean?
- Adjust?
- Included locales?

(For Firefox iOS we had a script that would take the `.IPA` file and look at the actual values injected for API keys and settings - this saved us a couple of times when unexpected values were put in)

# Promoting a release from the Beta track to the Release track

Who is responsible for promoting a new release from Beta to Release.
