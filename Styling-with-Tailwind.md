If you'd like to use [Tailwind CSS] in your application you'll need to use it as a PostCSS plugin via Webpack's loader (see [the installation guide]).

- Install the relevant dependencies:

    ```bash
    $ npm install --save-dev autoprefixer postcss postcss-loader tailwindcss
    ```

- Create a new file named `./client/tailwind.config.js`, containing:

    ```js
    module.exports = {
      content: [
        "./client/src/**/*.{html,js}",
      ],
      theme: {
        extend: {},
      },
      plugins: [],
    };
    ```

- Create a new file named `./client/src/index.css`, containing:

    ```css
    @tailwind base;
    @tailwind components;
    @tailwind utilities;
    ```

- Update `./client/src/index.js` to include:

    ```js
    import "./index.css";
    ```

- Update the CSS loading rule in `./client/webpack/common.config.js` to be:

    ```js
      {
        test: /\.css$/,
        use: [
          "style-loader",
          "css-loader",
          {
            loader: "postcss-loader",
            options: {
              postcssOptions: {
                plugins: {
                  tailwindcss: {
                    config: "./client/tailwind.config.js",
                  },
                  autoprefixer: {},
                },
              },
            },
          },
        ],
      },
    ```

If you run `npm run dev` or `npm run serve` at this point, you should see the output includes:

```
warn - No utility classes were detected in your source files. If this is unexpected, double-check the `content` option in your Tailwind CSS configuration.
warn - https://tailwindcss.com/docs/content-configuration
```

This tells you that Tailwind is correctly installed and set up, but not currently being used. You should now be able to use Tailwind's CSS classes in your components.

  [Tailwind CSS]: https://tailwindcss.com
  [the installation guide]: https://tailwindcss.com/docs/installation/using-postcss
