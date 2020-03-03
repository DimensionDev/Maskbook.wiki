You should set up `git-flow` (See Appendix A) first to release Maskbook.

# Draft a new release

The new release will be based on the `master` branch. Let's assume the new version is 1.42.0.

- Ensure the `master` branch and the `released` branch is up to date.
- Run `git flow release start 1.42.0`
- Change the project version to `1.42.0` in `package.json` and `src/manifest.json` then commit it (e.g.: https://github.com/DimensionDev/Maskbook/commit/fe8adb987d878eccb992d18d360eabc5b6be2986)
- `git flow release publish` (Note: This doesn't "release" the next version, it just upload the branch to GitHub)
- Go to `https://github.com/DimensionDev/Maskbook/compare/release/1.42.0?expand=1` to create a pull request (target: `master`)
- Copy the following template to the pull request details:

```markdown
# Chrome Web Store
- [ ] Install as a new user, set up Facebook
- [ ] Install as a new user, set up Twitter
- [ ] Install as a new user, set up Facebook, and Twitter
- [ ] Set up in the last released version, then upgrade to this version (Can be omitted if there is nothing need to be "upgrade")
- [ ] Install as a returning user
- [ ] Release on the Chrome Web Store

# Firefox Addon
- [ ] Install as a new user, set up Facebook
- [ ] Install as a new user, set up Twitter
- [ ] Install as a new user, set up Facebook, and Twitter
- [ ] Install as a returning user
- [ ] Set up in the last released version, then upgrade to this version (Can be omitted if there is nothing need to be "upgrade")
- [ ] (Firefox for Android) Install as a new user, set up Facebook
- [ ] (Firefox for Android) Install as a new user, set up Twitter
- [ ] (Firefox for Android) Install as a new user, set up Facebook, and Twitter
- [ ] (Firefox for Android) Install as a returning user
- [ ] (Firefox for Android) Setup in the last released version, then upgrade to this version (Can be omitted if there is nothing need to be "upgrade")
- [ ] Release on the Firefox Addon

# Release on GitHub
- [ ] Changelog
    - [ ] Release on Github
```
- Test the release. If there is any bug, fix it directly on the `release/1.42.0` branch. Fixes will be included in the master after the release finished.
- (...The step above may continue for days)
- Ensure the `master` branch, `release/1.42.0` and the `released` branch is up to date.
- **Remove** the ./.git/hooks folder (because the commit linter will break the git-flow CLI)
- Ensure the npm package `conventional-changelog-cli` is installed globally on your machine to generate changelog (`npx` may work as well)
- Run `conventional-changelog -p angular -r 0` to generate the changelog. You may want to pipe it to the clipboard like `conventional-changelog -p angular -r 0 | clip`.
- Run `git flow finish`
- (Git flow will open an editor. Write the tag version: ) `1.42.0` (**DO NOT** add a "v" prefix! Then save the file.)
- (On the `master` branch, run): `git push --tags`
- (On the `released` branch, run): `git push --tags`
- Wait for the CI task on the `released` branch complete. See https://github.com/DimensionDev/Maskbook/commits/released
- Check out the https://github.com/DimensionDev/Maskbook/releases page, edit the release, add a changelog to it.
- Release the draft.
- Download All compiled zip files and source code zip.
- To upload them to the store, see the *Appendix B*

# Draft a hotfix on the current tag

The hotfix will be based on the `released` branch. Let's assume the new version is 1.42.1.

- Ensure the `master` branch and the `released` branch is up to date.
- Run `git flow hotfix start 1.42.1`
- Change the project version to `1.42.1` in `package.json` and `src/manifest.json` then commit it
- `git flow hotfix publish`
- Go to `https://github.com/DimensionDev/Maskbook/compare/hotfix/1.42.1?expand=1` to create a pull request (target: `released`)
- Add bug fix directly on the `hotfix/1.42.1` branch.
- (...The step above may continue for days)
- Ensure the `master` branch, `hotfix/1.42.1` and the `released` branch is up to date.
- **Remove** the ./.git/hooks folder (because the commit linter will break the git-flow CLI)
- Run `git flow hotfix finish 1.42.1`
- (Git flow will open an editor. Write the tag version: ) `1.42.1` (**DO NOT** add a "v" prefix! Then save the file.)
- (On the `master` branch, run): `git push --tags`
- (On the `released` branch, run): `git push --tags`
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