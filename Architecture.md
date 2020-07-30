## Development Mode

In development mode, Nodemon and the Webpack dev server are used to run the client and server separately, with API requests proxied to the backend.

![Starter Kit Development Mode](https://i.stack.imgur.com/DgCmR.png)

## Production Mode

In production mode, all of the code is transpiled (using Babel) and the client code is bundled (using Webpack). Express serves both the API endpoints _and_ the bundled client code.

![Starter Kit Production Mode](https://i.stack.imgur.com/TwFg8.png)
