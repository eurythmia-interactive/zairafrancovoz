## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Deployment

This project deploys to Cloudflare Workers using the `cf` CLI tool.

### Quick Deploy

```bash
# Deploy to production
npx cf deploy
```

### Authentication

If you get an authentication error, you need to log in first:

```bash
# Authenticate with Cloudflare
npx cf auth login
```

This will open a browser window. Follow the OAuth flow to authenticate.

### Deployment Details

- **Worker Name**: `zairafrancovoz`
- **Production URL**: https://zairafrancovoz.com
- **Worker URL**: https://zairafrancovoz.eurythmia-interactive.workers.dev
- **Config File**: `cloudflare.config.ts`

### Deployment Process

1. The `cf deploy` command automatically:
   - Builds the Astro site (`npm run build`)
   - Uploads assets to Cloudflare
   - Deploys to the `zairafrancovoz` worker

2. After deployment, you'll see output like:
   ```
   ✨ Success! Uploaded X files
   Deployed zairafrancovoz triggers
   https://zairafrancovoz.eurythmia-interactive.workers.dev
   ```

### Important Notes

- The worker name is defined in `cloudflare.config.ts` as `zairafrancovoz`
- Build output goes to `.cloudflare/output/v1/workers/default/assets/`
- Static assets are served from the `public/` directory
- The site uses Cloudflare Pages for static hosting with Workers for server-side features

### Troubleshooting

**Authentication Error**: Run `npx cf auth login` to re-authenticate

**Build Fails**: Check that all dependencies are installed with `npm install`

**Wrong Worker Name**: Verify `cloudflare.config.ts` has `name: "zairafrancovoz"`
