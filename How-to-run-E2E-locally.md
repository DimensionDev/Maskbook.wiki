## Setup

Clone the Maskbook repo and ensure dependencies to be successfully installed. It's OK if you install dependencies with `PUPPETEER_SKIP_DOWNLOAD=true` enabled, you can download a single chromium build from https://download-chromium.appspot.com/ or https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html according to your os.

```bash
git@github.com:DimensionDev/Maskbook.git && cd Maskbook
rm -rf node_modules && env PUPPETEER_SKIP_DOWNLOAD=true npm i --force 
```

## Configuration

The E2E testing process runs in production. Since real SNS accounts should be provided to login and run testing cases. To specific SNS accounts, you should create a copy of the `.env/e2e-template` under the `.env/` folder. The copy configuration should be named in `e2e-[mode]` pattern. Eg. if you wanna run E2E with the production build of the plugin. Create a file `.env/e2e-production`. For developing build create a file `.env/e2e-development` instead.

**Don't trace your local configuration with git. Otherwise, you may leak your personal accounts to Github.**

## Build for E2E

Because of the restriction of Puppeteer. We should provide a modified build (with all shadow roots created in open mode) for it. To create that kind of build run scripts with the `-e2e` suffix. Eg. for production build use `npm run build-e2e`, for development build use `npm run start-e2e`.

## Run

```bash
# run all testing cases
env target=E2E env CHROMIUM_PATH=/path/to/Chromium.app/Contents/MacOS/Chromium npm run test:e2e

# run testing cases with a name filter
env target=E2E env CHROMIUM_PATH=/path/to/Chromium.app/Contents/MacOS/Chromium npm run test:e2e [name]
```