# Draft a new release

- Create a new issue with the "release" template.
- Test the release. If there is any bug, fix it directly on the PR. Fixes will be included in the master after the release finished.
- (...The step above may continue for days)
- Merge the PR
- Wait for the CI task on the `released` branch complete. See https://github.com/DimensionDev/Maskbook/commits/released
- Check out the https://github.com/DimensionDev/Maskbook/releases page, edit the release, add a changelog to it.
- Release the draft.
- Download All compiled zip files and source code zip.
- To upload them to the store, see the *Appendix B*

# Draft a hotfix on the current tag

- Create a new issue with the "release" template, title **must** be "hotfix".
- The bot will create 2 new PRs for it.
- Add bug fix directly on the `hotfix/NEWVERSION` branch.
- (...The step above may continue for days)
- Once it is ready, mark the PR as ready for review, the bot will do the rest of jobs.
- Wait for the CI task on the `released` branch complete. See https://github.com/DimensionDev/Maskbook/commits/released
- Check out the https://github.com/DimensionDev/Maskbook/releases page, edit the release, add a changelog to it.
- Release the draft.
- Download All compiled zip files and source code zip.
- To upload them to the store, see the *Appendix B*

# Draft a new release for Android & iOS

- Ensure the `master` branch and the `master-android` (or `master-ios`, based on what you are releasing) branch is up to date.
- Run `git checkout -q -b sync-android-and-master --no-track HEAD`
- Run `git rebase master` then resolve all conflicts.
- Run `git push -u origin sync-android-and-master`
- Create a new Pull Requests: Title: `Sync android => master`, compare `sync-android-and-master` with base branch `master` with the template:

```markdown
This is a normal pull request to make sure all changes in the master-android is merged back to the master branch.
```

- Create another new Pull Request: Title: `Sync master => android`, compare `sync-android-and-master` with base branch `master-android` with the template: (Example: https://github.com/DimensionDev/Maskbook/pull/834)

```markdown
## Checklist
- [ ] This version is work for Android

## Note
- This PR will update the Maskbook version on Android to the latest version.

- By approving this pull request, you agree to replace the current `master-android` branch with this branch.

- This branch contains all changes from both `master` and `master-android`

- If there is any bug, fix it and push it to this branch. Then it will merge into both `master` and `master-android`. (With this PR and another PR from this branch => `master` branch)
```

- Following steps to be done.

# Appendix A: Setup `git-flow`

- Install git-flow
- Have `master`, `released` branch in your repo
- `git flow init`

```
No branches exist yet. Base branches must be created now.
Branch name for production releases: [master]
############################################# ^ write "released" here
Branch name for "next release" development: [develop]
##################################################### ^ write "master" here
How to name your supporting branch prefixes? 
############################################# ^ press enter to use the default value
Feature branches? [feature/]
############################ ^ press enter to use the default value
Release branches? [release/]
############################ ^ press enter to use the default value
Hotfix branches? [hotfix/]
########################## ^ press enter to use the default value
Support branches? [support/] 
############################ ^ press enter to use the default value
Version tag prefix? []
####################### ^ write "v" here
```

OR

```bash
git config gitflow.branch.master released
git config gitflow.branch.develop master
git config gitflow.prefix.feature feature/
git config gitflow.prefix.release release/
git config gitflow.prefix.hotfix hotfix/
git config gitflow.prefix.support support/
git config gitflow.prefix.versiontag v
```

See [Homebrew/homebrew-core#8471](https://github.com/Homebrew/homebrew-core/issues/8471) Deprecate git-flow and use git-flow-avh instead

# Appendix B: Upload the release to Chrome & Firefox store

## Chrome:

- Open https://chrome.google.com/webstore/developer/edit/jkoeaghipilijlahjplgbfiocjhldnap
- Select the package for Chrome
- Upload it
- Publish changes

## Firefox:

- Open https://addons.mozilla.org/en-US/developers/addon/maskbook/edit
- Click `Upload New Version`
- Select the package for Firefox
- Make sure both `Firefox` and `Firefox for Android` is selected
- Continue
- `Do You Need to Submit Source Code?` Select **Yes**
- Select the source file zip (DO NOT create the zip on your machine. There may be some unwanted old files and Firefox will reject it.)
- Write Release note
- In the `Notes to Reviewer:` DON'T forget to write the latest build step. e.g.
```
yarn
yarn build:firefox
```
- Submit the version