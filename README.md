# darkdocs-shop-api

darkdocs shop api is an application containing JavaScript. The checked-in dependency manifests use Express, MongoDB via Mongoose. Source modules cover `authentication`, `banks`, `cheques`, `dumps`, `funds`, `information`, `instructions`, `logins`, `orders`, `users`.

## Repository layout

- `src/` — 31 tracked file(s); source examples: `src/controllers/authentication.js`, `src/controllers/banks.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/darkdocs-shop-api.git
cd darkdocs-shop-api
```

### Node package: `package.json`

Use Node.js and npm (14.x declared in the manifest).

```sh
npm install
```

- `npm run dev` — runs the declared `dev` script (`nodemon src/index.js`).
- `npm run start` — runs the declared `start` script (`node src/index.js`).
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Configuration

The application declares `dotenv`. Review environment-variable references in the source and supply your own local values before starting it. Keep credentials out of Git; do not reuse committed credentials.

## Source entry points

- [src/controllers/authentication.js](src/controllers/authentication.js)
- [src/controllers/banks.js](src/controllers/banks.js)
- [src/controllers/cheques.js](src/controllers/cheques.js)
- [src/controllers/dumps.js](src/controllers/dumps.js)
- [src/controllers/funds.js](src/controllers/funds.js)
- [src/controllers/information.js](src/controllers/information.js)
- [src/controllers/instructions.js](src/controllers/instructions.js)
- [src/controllers/logins.js](src/controllers/logins.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
