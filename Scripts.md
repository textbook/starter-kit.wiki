## CodeYourFuture version

Various scripts are provided in the package file, but many are helpers for other scripts; here are the ones you'll commonly use:

- `dev`: starts the frontend and backend in dev mode, with file watching (note that the backend runs on port 3100, and the frontend is proxied to it - see [[Architecture#Development Mode]]).
- `lint`: runs ESLint against all the JavaScript in the project.
- `serve`: builds and starts the app in production mode (see [[Architecture#Production Mode]]) locally.

## Full version

The full version of the starter kit adds the following scripts (mostly related to testing):

- `dev:test`: checks that the dev command can start up correctly, then shuts it down.
- `e2e`: builds and starts the app in production mode and runs the Cypress tests against it.
- `e2e:dev`: builds and starts the app in dev mode and runs the Cypress tests against it.
- `e2e:local`: opens Cypress on the desktop, instead of running it in the background. **Note** *doesn't* start the app.
- `ship`: runs lint, then test, then e2e; ideal before a git push.
- `test`: runs the Jest unit and integration tests.
- `test:mutate`: runs mutation testing using Stryker. **Note** this is experimental, it's not part of the CI build.
- `test:watch`: runs the unit and integration tests in watch mode.