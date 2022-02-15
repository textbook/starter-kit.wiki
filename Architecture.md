This starter kit is designed to create a monolithic web application. Why? Having a single app in a single repo makes the following easier:

- Dev setup - clone a single repo and you're ready to go;
- Routing - no need for [CORS] configuration or service discovery to connect the frontend and backend (see [my blog post](https://blog.jonrshar.pe/2020/Sep/19/spa-config.html) for more information on configuring single-page apps);
- CI/CD - no need for synchronising between multiple repos; and
- Code consistency - a single set of ESLint and Babel configuration, so you can use the same language features and code style throughout.

There are other ways to build apps with different trade-offs, e.g. microservice architectures have grown in popularity, but this is often a sensible starting point.

## Mermaid?

```mermaid
sequenceDiagram
    participant dotcom
    participant iframe
    participant viewscreen
    dotcom->>iframe: loads html w/ iframe url
    iframe->>viewscreen: request template
    viewscreen->>iframe: html & javascript
    iframe->>dotcom: iframe ready
    dotcom->>iframe: set mermaid data on iframe
    iframe->>iframe: render mermaid
```

## Development Mode

In development mode, Nodemon and the Webpack dev server are used to run the client and server separately, with requests to `/api` endpoints proxied to the backend.

![Starter Kit Development Mode](https://i.stack.imgur.com/DgCmR.png)

Using a proxy like this gives us *development-production parity*; we don't to add need any special configuration for either client or server to run the app locally.

### Development request lifecycle

The diagram below shows what happens when a page gets loaded in [[Architecture#Development Mode]]:

[![](https://sequence.davidje13.com/render/Browser%20is%20a%20person/Browser%20-%3E%20%2BWebpack%20dev%20server%3A%20%60GET%20%3A3000%2F...%60/note%20right%20of%20Webpack%20dev%20server%3A%20Responds%20to%20every%20client-side%20route%20(%22page%22)%20with%20%60index.html%60/Webpack%20dev%20server%20-%3E%20Webpack%20dev%20server%3A%20Served%20from%20%60.%2Fclient%2Fsrc%60/Browser%20%3C--%20-Webpack%20dev%20server%3A%20%60index.html%60/Browser%20-%3E%20%2BWebpack%20dev%20server%3A%20%60GET%20%3A3000%2F%7Bthing%7D.js%60/Webpack%20dev%20server%20-%3E%20Webpack%20dev%20server%3A%20Transpiled%20and%20served%20from%20%60.%2Fclient%2Fsrc%60/Browser%20%3C--%20-Webpack%20dev%20server%3A%20%60%7Bthing%7D.js%60/Browser%20-%3E%20%2BWebpack%20dev%20server%3A%20%60GET%20%3A3000%2Fapi%2F...%60/note%20right%20of%20Webpack%20dev%20server%3A%20%60%2Fapi%60%20routes%20are%20CRUD%20endpoints/Webpack%20dev%20server%20-%3E%20%2BExpress%3A%20*Proxy*%20-%20%60GET%20%3A3100%2Fapi%2F.../Database%20is%20a%20database/Express%20-%3E%20%2BDatabase%3A%20Read/Express%20%3C--%20-Database%3A%20Data/Webpack%20dev%20server%20%3C--%20-Express%3A%20%60JSON%60/Browser%20%3C--%20-Webpack%20dev%20server%3A%20%60JSON%60/terminators%20box.svg)](https://sequence.davidje13.com/#edit:Browser%20is%20a%20person//Browser%20-%3E%20%2BWebpack%20dev%20server%3A%20%60GET%20%3A3000%2F...%60/note%20right%20of%20Webpack%20dev%20server%3A%20Responds%20to%20every%20client-side%20route%20(%22page%22)%20with%20%60index.html%60/Webpack%20dev%20server%20-%3E%20Webpack%20dev%20server%3A%20Served%20from%20%60.%2Fclient%2Fsrc%60/Browser%20%3C--%20-Webpack%20dev%20server%3A%20%60index.html%60///Browser%20-%3E%20%2BWebpack%20dev%20server%3A%20%60GET%20%3A3000%2F%7Bthing%7D.js%60/Webpack%20dev%20server%20-%3E%20Webpack%20dev%20server%3A%20Transpiled%20and%20served%20from%20%60.%2Fclient%2Fsrc%60/Browser%20%3C--%20-Webpack%20dev%20server%3A%20%60%7Bthing%7D.js%60//Browser%20-%3E%20%2BWebpack%20dev%20server%3A%20%60GET%20%3A3000%2Fapi%2F...%60/note%20right%20of%20Webpack%20dev%20server%3A%20%60%2Fapi%60%20routes%20are%20CRUD%20endpoints/Webpack%20dev%20server%20-%3E%20%2BExpress%3A%20*Proxy*%20-%20%60GET%20%3A3100%2Fapi%2F.../Database%20is%20a%20database/Express%20-%3E%20%2BDatabase%3A%20Read/Express%20%3C--%20-Database%3A%20Data/Webpack%20dev%20server%20%3C--%20-Express%3A%20%60JSON%60/Browser%20%3C--%20-Webpack%20dev%20server%3A%20%60JSON%60//terminators%20box)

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

[![](https://sequence.davidje13.com/render/Browser%20is%20a%20person/Browser%20-%3E%20%2BServer%3A%20%60GET%20%2F...%60/Server%20-%3E%20Server%3A%20Loaded%20from%20%60.%2Fdist%2Fstatic%2F%60/note%20right%20of%20Server%3A%20Responds%20to%20every%20client-side%20route%20(%22page%22)%20with%20%60index.html%60/Browser%20%3C--%20-Server%3A%20%60index.html%60/Database%20is%20a%20database/Browser%20-%3E%20%2BCDN%3A%20%60GET%20%2F%7Bthing%7D.js%60/note%20right%20of%20CDN%3A%20E.g.%20React%20is%20loaded%20from%20%60unpkg.com%60/Browser%20%3C--%20-CDN%3A%20%60%7Bthing%7D.js%60/Browser%20-%3E%20%2BServer%3A%20%60GET%20%2F%7Bthing%7D.js%60/Server%20-%3E%20Server%3A%20Loaded%20from%20%60.%2Fdist%2Fstatic%2F%60/note%20right%20of%20Server%3A%20Bundled%20client%20code/Browser%20%3C--%20-Server%3A%20%60%7Bthing%7D.js%60/Browser%20-%3E%20%2BServer%3A%20%60GET%20%2Fapi%2F...%60/Server%20-%3E%20%2BDatabase%3A%20Read/Server%20%3C--%20-Database%3A%20Data/note%20right%20of%20Server%3A%20%60%2Fapi%60%20routes%20are%20CRUD%20endpoints/Browser%20%3C--%20-Server%3A%20%60JSON%60/terminators%20box.svg)](https://sequence.davidje13.com/#edit:Browser%20is%20a%20person//Browser%20-%3E%20%2BServer%3A%20%60GET%20%2F...%60/Server%20-%3E%20Server%3A%20Loaded%20from%20%60.%2Fdist%2Fstatic%2F%60/note%20right%20of%20Server%3A%20Responds%20to%20every%20client-side%20route%20(%22page%22)%20with%20%60index.html%60/Browser%20%3C--%20-Server%3A%20%60index.html%60//Database%20is%20a%20database//Browser%20-%3E%20%2BCDN%3A%20%60GET%20%2F%7Bthing%7D.js%60/note%20right%20of%20CDN%3A%20E.g.%20React%20is%20loaded%20from%20%60unpkg.com%60/Browser%20%3C--%20-CDN%3A%20%60%7Bthing%7D.js%60//Browser%20-%3E%20%2BServer%3A%20%60GET%20%2F%7Bthing%7D.js%60/Server%20-%3E%20Server%3A%20Loaded%20from%20%60.%2Fdist%2Fstatic%2F%60/note%20right%20of%20Server%3A%20Bundled%20client%20code/Browser%20%3C--%20-Server%3A%20%60%7Bthing%7D.js%60//Browser%20-%3E%20%2BServer%3A%20%60GET%20%2Fapi%2F...%60/Server%20-%3E%20%2BDatabase%3A%20Read/Server%20%3C--%20-Database%3A%20Data/note%20right%20of%20Server%3A%20%60%2Fapi%60%20routes%20are%20CRUD%20endpoints/Browser%20%3C--%20-Server%3A%20%60JSON%60//terminators%20box)

[CORS]: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
[Heroku]: https://devcenter.heroku.com/articles/nodejs-support