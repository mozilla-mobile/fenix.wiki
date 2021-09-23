# Guide to review and merge contributor PRs for Firefox Android team members

Contributor PRs will run a specific suite of CI tests (excluding UI tests) in order to protect secrets. Once a Firefox Android team member has reviewed the PR and deemed it safe, we can use the following steps to run the full CI suite.

## Command line instructions

_Note: these instructions use https://cli.github.com/_

1. Fetch upstream changes and locally check out the contributor's branch onto your fork
```sh
git fetch --all
gh pr checkout <PR number>` or `gh pr checkout <PR number> -R mozilla-mobile/fenix

# Example: 
gh pr checkout 12345 -R mozilla-mobile/fenix # for https://github.com/mozilla-mobile/fenix/pull/12345
```
2. Rename your local branch's name
```
git branch -m <new branch name>

# Example: If the contributor's branch is named `eliserichards:my-fun-branch1`
git branch -m ci-for-my-fun-branch1
```

3. Push branch to your fork using any branch name:
```sh
git push origin <pr-branch-name>

# Example: If the contributor's branch is named `eliserichards:my-fun-branch1`
git push origin ci-for-my-fun-branch1
```

**Do not use the contributor's branch name exactly.** This may trigger a situation where the contributor PR blocks the merge queue and we're unable to land any changes.

4. Create a PR from _your fork's_ copy of the branch e.g. https://github.com/mozilla-mobile/fenix/compare/master...eliserichards:my-fun-branch1

Once you create this PR, all of the CI will run. Once everything is green, you will be able to add the "needs landing" label to merge.

Please try to note in the PR description which PR you are running CI for.

5. Merge _your_ PR, and close the original PR since it is no longer needed. **Do not merge the original contributor PR:** while it'd be preferable, it will block the merge queue requiring manual intervention! See [#20598](https://github.com/mozilla-mobile/fenix/issues/20598): the functionality appears to have broken with the introduction of mergify.
