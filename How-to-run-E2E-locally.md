## Setup

Clone the Maskbook repo and ensure dependencies to be successfully installed. It's OK if you install dependencies with `PUPPETEER_SKIP_DOWNLOAD=true` enabled, you can download a single chromium build from https://download-chromium.appspot.com/ or https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html according to your os.

```bash
git@github.com:DimensionDev/Maskbook.git && cd Maskbook
rm -rf node_modules && env PUPPETEER_SKIP_DOWNLOAD=true npm i --force 
```

## Configuration

The E2E testing process runs in production. Since real SNS accounts should be provided to login and run testing cases. To specific SNS accounts, you should create a copy of the `.env/e2e-template` under the `.env/` folder. The copy configuration should be named in `e2e-[mode]` pattern. Eg. if you wanna run E2E with the production build of the plugin. Create a file `.env/e2e-production`. For developing build create a file `.env/e2e-test` instead.

## Build for E2E

Because of some restrictions of the puppeteer. We should provide a modified build (with all shadow roots created in open mode) for it. To create that kind of build run scripts with the `:e2e` suffix added at the end of the task name. Eg. for E2E modified production build use `npm run build:e2e`, for E2E modified development build use `npm run start:e2e`.

## Run

```bash
env target=E2E env CHROMIUM_PATH=/path/to/Chromium.app/Contents/MacOS/Chromium npm run test:e2e # run all testing cases
env target=E2E env CHROMIUM_PATH=/path/to/Chromium.app/Contents/MacOS/Chromium npm run test:e2e [name] # run all testing cases with name filter
```