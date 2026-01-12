# Nuxt Cloudflare with Sentry - Reproduction

This is a minimal reproduction for the issue mentioned in this GitHub discussion: https://github.com/getsentry/sentry-javascript/discussions/18587

- Sentry is set up for Cloudflare with this plugin: `server/api/sentry.ts`
- The endpoint with the error is located at: `server/api/error-endpoint.ts`
- There is no `sentry.client.config.ts` file, as Sentry is only set up for the server side (Cloudflare) in this reproduction

## Setup

Make sure to install dependencies:

```bash
# npm
npm install
```

And set the variables for the Sentry config:

- A DSN in `server/api/sentry.ts`
- Optionally, add `org` and `project` in the `nuxt.config.ts` file for source map uploads

## Build and Reproduce

Build the project:

```bash
npm run build
```

and run the Cloudflare preview:

```bash
npm run preview:cf
```

Locally preview production build:

- http://localhost:8787/api/error-endpoint

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.
