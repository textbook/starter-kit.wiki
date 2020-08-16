Source for diagrams generated using https://sequence.davidje13.com/

[[Architecture#Production request lifecycle]]

```
Browser is a person

Browser -> +Server: `GET /...`
Server -> Server: Loaded from `./dist/static/`
note right of Server: Responds to every client-side route ("page") with `index.html`
Browser <-- -Server: `index.html`

Database is a database

Browser -> +CDN: `GET /{thing}.js`
note right of CDN: E.g. React is loaded from `unpkg.com`
Browser <-- -CDN: `{thing}.js`

Browser -> +Server: `GET /{thing}.js`
Server -> Server: Loaded from `./dist/static/`
note right of Server: Bundled client code
Browser <-- -Server: `{thing}.js`

Browser -> +Server: `GET /api/...`
Server -> +Database: Read
Server <-- -Database: Data
note right of Server: `/api` routes are CRUD endpoints
Browser <-- -Server: `JSON`

terminators box
```

[[Architecture#Development request lifecycle]]

```
Browser is a person

Browser -> +Webpack dev server: `GET :3000/...`
note right of Webpack dev server: Responds to every client-side route ("page") with `index.html`
Webpack dev server -> Webpack dev server: Served from `./client/src`
Browser <-- -Webpack dev server: `index.html`


Browser -> +Webpack dev server: `GET :3000/{thing}.js`
Webpack dev server -> Webpack dev server: Transpiled and served from `./client/src`
Browser <-- -Webpack dev server: `{thing}.js`

Browser -> +Webpack dev server: `GET :3000/api/...`
note right of Webpack dev server: `/api` routes are CRUD endpoints
Webpack dev server -> +Express: *Proxy* - `GET :3100/api/...
Database is a database
Express -> +Database: Read
Express <-- -Database: Data
Webpack dev server <-- -Express: `JSON`
Browser <-- -Webpack dev server: `JSON`

terminators box
```