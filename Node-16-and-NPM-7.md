Node 15 introduced a new major version of NPM, [v7](https://github.blog/2021-02-02-npm-7-is-now-generally-available/), with a new format for the `package-lock.json`. This is also used in Node 16, which will become the next LTS Node version in October 2021. It's probably not a good idea to use multiple major NPM versions at once, so I recommend sticking to Node 14 (or 12, which still has LTS support) and NPM 6 or doing one migration to the new version then getting everyone to use it.

If you decide you want to use Node 16 and NPM 7, make the following changes:

- Edit `.nvmrc` to refer to the appropriate Node 16 version (currently `16.3.0`)

- Make the same update in the `Dockerfile`

- Using NPM 7 (you can check with `npm -v`), run `npm install` to update the lockfile

- Edit the `engines` entry in `package.json` to:

    ```json
    "engines": {
      "node": "^16",
      "npm": "^7"
    }
    ```

- Update any of the documentation that refers to the Node version (currently: `README.md`, `.github/ISSUE_TEMPLATE/bug-report.md`), if you haven't swapped it for your own content already

- If you're using the GitHub Actions pipeline, update the `node-version` used by `actions/setup-node` in `.github/workflows/push.yml`