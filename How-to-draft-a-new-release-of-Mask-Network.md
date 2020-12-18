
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