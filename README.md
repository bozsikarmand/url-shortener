**English** · [Magyar](README.hu.md)

# LinkyLinky – URL shortener

A small self-hosted URL shortener that runs on Netlify. This repository is a copy of [LinkyLinky](https://github.com/philhawksworth/linkylinky) by **Phil Hawksworth**, who wrote the project (72 of the 73 commits, February–March 2018). My only change is one edit to `.env-sample` in December 2018.

![LinkyLinky screenshot](screenshot.jpg)

## How it works

1. The page posts the long URL to a Netlify Function, `generate-route`.
2. The function makes a short code from the current time with Hashids and stores the pair as a submission of a Netlify form called `routes`.
3. A build hook rebuilds the site. During the build, `gulp get:routes` reads all form submissions through the Netlify API and writes them to a Netlify `_redirects` file as `302` redirects.
4. Until the new deploy is live, the page resolves the short code itself through a second function, `get-route`, and redirects in the browser.

Upstream describes it as suited to personal use or a few thousand short URLs, not to large or commercial sites.

## Layout

```
src/pages/        HTML pages (index, routes form stub)
src/js/linky.js   client-side form handling and fallback redirect
src/scss/         styles
src/lambda/       Netlify Functions: generate-route.js, get-route.js
gulpfile.js       build tasks (render, scss, js, get:routes, serve, watch)
netlify.toml      Netlify build settings
.env-sample       template for local environment variables
```

## Tech

- Node.js with Yarn, Gulp 3, Sass.
- Netlify Functions (AWS Lambda) built with `netlify-lambda`, Netlify Forms and the Netlify API.
- Hashids for short codes; `request` and `dotenv`.

The toolchain dates from 2018 and may not install on current Node.js versions.

## Configuration

Set two environment variables on Netlify, and in a local `.env` file based on `.env-sample`:

- `ROUTES_FORM_ID` – the ID of the `routes` form on your Netlify site.
- `API_AUTH` – a Netlify personal access token, used to read the form submissions.

Then create a build hook on Netlify and call it whenever a new submission is posted to the `routes` form, so that new redirects are deployed. Never commit a real token.

## How to run

```sh
yarn install
yarn start   # gulp build, watch and local server
yarn build   # production build into dist/ and functions/
```

Deployment is meant to happen on Netlify, which runs `yarn run build` and publishes `dist/` (see `netlify.toml`).

## Status

Archived. Kept for reference and not maintained.

## Licence

Apache License 2.0, as in the upstream project. See [LICENSE](LICENSE). Copyright for the original work belongs to Phil Hawksworth.

## Authors

- Phil Hawksworth – original author of LinkyLinky
- Armand Viktor Bozsik – this copy
