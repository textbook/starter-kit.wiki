This starter kit is designed to create a monolithic web application. Why? Having a single app in a single repo makes the following easier:

- Dev setup - clone a single repo and you're ready to go;
- Routing - no need for [CORS] configuration or service discovery to connect the frontend and backend (see [my blog post](https://blog.jonrshar.pe/2020/Sep/19/spa-config.html) for more information on configuring single-page apps);
- CI/CD - no need for synchronising between multiple repos; and
- Code consistency - a single set of ESLint and Babel configuration, so you can use the same language features and code style throughout.

There are other ways to build apps with different trade-offs, e.g. microservice architectures have grown in popularity, but this is often a sensible starting point.

## Development Mode

In development mode, Nodemon and the Webpack dev server are used to run the client and server separately, with requests to `/api` endpoints proxied to the backend.

![Starter Kit Development Mode](https://i.stack.imgur.com/DgCmR.png)

Using a proxy like this gives us *development-production parity*; we don't to add need any special configuration for either client or server to run the app locally.

### Development request lifecycle

The diagram below shows what happens when a page gets loaded in [[Architecture#Development Mode]]: 

![Development mode request/response sequence diagram](https://i.stack.imgur.com/EapmN.png)

*(Generated with https://sequence.davidje13.com/)*

## Production Mode

In production mode, all of the code is transpiled (using Babel) and the client code is bundled (using Webpack). Express serves both the API endpoints _and_ the bundled client code.

![Starter Kit Production Mode](https://i.stack.imgur.com/TwFg8.png)

This usage of `build` and `start` is to match the buildpack process used by e.g. [Heroku], which basically carries out the following:

- `npm install` - install all of the dependencies
- `npm run build` - build the production code from the raw source
- `npm prune --production` - strip out the development dependencies
- `npm start` - run the production code

### Production request lifecycle

The diagram below shows what happens when a page gets loaded in [[Architecture#Production Mode]]: 

![Production mode request/response sequence diagram](https://i.stack.imgur.com/VxKbm.png)

*(Generated with https://sequence.davidje13.com/)*

[CORS]: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
[Heroku]: https://devcenter.heroku.com/articles/nodejs-support