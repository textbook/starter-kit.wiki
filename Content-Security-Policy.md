Since version 4.0.0 of [Helmet][1] (see [the changelog][2]) the default configuration includes some Content-Security-Policy directives. This causes errors for some styles and scripts (e.g. the externalised React/React-DOM packages from unpkg.com). This upgrade got applied in [`acece0c`][3]. A fix was applied in [`8e6c17f`][4], but if you're using a version in-between or upgrade Helmet yourself in a project based on an earlier version of the starter kit, you will need to add some configuration to get everything working again. In `server/app.js` replace:

```js
app.use(helmet());
```

with:

```js
app.use(helmet({
	contentSecurityPolicy: {
		directives: {
			defaultSrc: ["'self'"],
			objectSrc: ["'none'"],
			scriptSrc: ["'self'", "unpkg.com", "polyfill.io"],
			styleSrc: ["'self'", "https: 'unsafe-inline'"],
			upgradeInsecureRequests: true,
		},
	},
}));
```

Note that the Cypress end-to-end tests did not detect this regression because it strips the Content-Security-Policy headers.

  [1]: https://www.npmjs.com/package/helmet
  [2]: https://github.com/helmetjs/helmet/blob/master/CHANGELOG.md#400---2020-08-02
  [3]: https://github.com/textbook/starter-kit/commit/acece0c0c9ab181f3dceaeaf5babdda85f4a2a6c
  [4]: https://github.com/textbook/starter-kit/commit/8e6c17ff73f4a491dda08456b643a975db76ca29
