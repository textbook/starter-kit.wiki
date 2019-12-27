The starter kit is set up to use NPM, but you can switch over to [Yarn](https://yarnpkg.com/en/) if you'd prefer. **Don't mix and match**, this will cause confusion (e.g. Heroku will complain: `Two different lockfiles found: package-lock.json and yarn.lock`).

## Switching to Yarn

 1. Delete the `package-lock.json` file (and, if you've `npm install`ed already, `node_modules/`)
 2. Run `yarn` to install the dependencies and build the `yarn.lock` file
 3. Update the `scripts` object in `package.json` to use `yarn` instead of `npm` to run commands, e.g. switch `"prebuild": "npm run cleanup",` to `"prebuild": "yarn cleanup",`
 4. Commit and push all of your changes
