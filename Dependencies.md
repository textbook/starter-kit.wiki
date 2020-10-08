In short:

 - Because the development dependencies are stripped out, anything you need Express to access at runtime **must** be a production dependency; and
 - To keep the build size small (Heroku has a [slug size limit][1] of 500Mb, the Cloud Foundry [manifest][2] sets a 128Mb quota), anything that's *not* needed by Express at runtime **should** be a development dependency.

## Build process

 - The **Heroku** deployment effectively goes through the following build process:

     1. `npm install` - install all dependencies, development and production
     2. `npm run build` - build the output in `dist/`
     3. `npm prune --production` - strip out the development dependencies

    At runtime, it just has to `npm start`.

 - With **Cloud Foundry** we build the `dist/` output locally or in a CI machine, then the buildpack only ever installs the production dependencies.

The development dependencies aren't available at runtime on either platform.

## New dependencies

If you are adding a dependency, then:

 - If it's something that the server needs at runtime (i.e. imported and used in `server/`), install it as a production dependency (`npm install <thing>`); or
 - If it's something that's part of the build process (Babel, Webpack), verification (ESLint, Jest, Cypress, etc.) or used in the React app (i.e. imported and used in `client/`), install it as a development dependency (`npm install --save-dev <thing>`).

  [1]: https://devcenter.heroku.com/articles/slug-compiler#slug-size
  [2]: https://github.com/textbook/starter-kit/blob/master/manifest.yml