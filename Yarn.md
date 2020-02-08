The starter kit is set up to use NPM, but you can switch over to [Yarn](https://yarnpkg.com/en/) if you'd prefer. **Don't mix and match**, this will cause confusion (e.g. Heroku will complain: `Two different lockfiles found: package-lock.json and yarn.lock`).

## Switching to Yarn

 1. [Install] Yarn
 1. Delete the `package-lock.json` file (and, if you've `npm install`ed already, `node_modules/`)
 1. Edit the entry `"yarn": "please use NPM"` in the `"engines"` section of the `package.lock` file to include the version of Yarn you're using (e.g. `"yarn": "1.21.1"`)
 1. Run `yarn` to install the dependencies and build the `yarn.lock` file
 1. Update the `scripts` object in `package.json` to use `yarn` instead of `npm` to run commands, e.g. switch `"prebuild": "npm run cleanup",` to `"prebuild": "yarn cleanup",`
 1. _[If using Heroku]_ see [Specifying a Yarn Version] for the changes to make to `app.json`
 1. _[If using Travis]_ see [Using yarn] for the changes to make to `.travis.yml`
 1. _[If using Cloud Foundry]_ check in the [buildpack releases] that the version of Yarn you want to use matches the version available in the buildpack, which is specified in `manifest.yml` 
 1. Commit and push all of your changes

[buildpack releases]: https://github.com/cloudfoundry/nodejs-buildpack/releases
[Install]: https://classic.yarnpkg.com/en/docs/install
[Specifying a Yarn Version]: https://devcenter.heroku.com/articles/nodejs-support#specifying-a-yarn-version
[Using yarn]: https://docs.travis-ci.com/user/languages/javascript-with-nodejs/#using-yarn
