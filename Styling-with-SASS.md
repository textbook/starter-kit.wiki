The client's Webpack configuration will load CSS for you by default, so you can `import "path/to/style.css";` as you can with Create React App and everything should just work. However, it's common to want to use a CSS preprocessor to reduce the verbosity of your style files.

For example, you may want to add in [SASS](https://sass-lang.com/) support. To do this, you need to install two new dependencies, [Webpack's `sass-loader`](https://webpack.js.org/loaders/sass-loader) and [Dart Sass](https://github.com/sass/dart-sass) (or [Node Sass](https://github.com/sass/node-sass), but this is now deprecated and the `sass-loader` docs _"highly recommend using Dart Sass"_):

```bash
npm install --save-dev sass-loader sass  # or sass-loader node-sass
```

and add a new rule for `.scss` files to `client/webpack/common.config.js` (whichever Sass dependency you selected will be picked up automatically):

```javascript
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  entry: "./client/src/index.js",
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        loader: "babel-loader?cacheDirectory",
      },
      {
        test: /\.(png|svg|jpe?g|gif)$/,
        loader: "file-loader",
      },
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"],
      },
      // New rule: start
      {
        test: /\.scss$/,
        use: ["style-loader", "css-loader", "sass-loader"],
      },
      // end
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      favicon: "./client/src/favicon.ico",
      template: "./client/src/index.html",
    }),
  ],
};
```

Now you can also `import "path/to/style.scss";` and see the styles applied to your components.

If you're using tests, you'll also have to update `jest.config.js`, adding `s?` to ensure `.scss` files can still be imported:

```javascript
      moduleNameMapper: {
        "\\.(png|svg|jpe?g|gif|s?css)$": "<rootDir>/__mocks__/fileMock.js",
      },
```