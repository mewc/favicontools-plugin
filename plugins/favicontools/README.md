# Favicon & App Icons (favicontools)

Check any website's favicon setup and generate a complete favicon and app-icon set from a logo, a website URL, an emoji or text.

## What it does

The plugin connects Claude (or ChatGPT and Codex) to the free favicontools MCP server at `https://favicontools.com/api/mcp` and adds one skill that tells the assistant how to use it:

- **Check** a live website's favicon, Apple touch icon, Android/PWA icons and web manifest, with a 0-100 score and, optionally, whether Google and Bing show the favicon.
- **Generate** a full set: `favicon.ico`, PNG sizes, Apple touch, Android and maskable PWA icons, light/dark favicons, a manifest, a zip and the `<head>` tags. Icons are rendered from your artwork with ordinary image processing; no AI image model is used.
- **Wire up** head tags, a manifest and exact file placement for Next.js, Vite, Astro, SvelteKit, Nuxt, WordPress, Shopify, plain HTML and more.
- **Badge** the tab icon with an unread count, status dot or loading spinner.

## Use it

Install it in Claude Code with:

```
/plugin install favicontools --marketplace mewc/favicontools-plugin
```

On claude.ai, add the marketplace `https://github.com/mewc/favicontools-plugin` under Customize → Plugins → Add marketplace → Add from a repository. Then ask things like:

- "Check the favicon on example.com and tell me what's missing."
- "Make a favicon set from our logo and install it in this Next.js app."
- "Add an unread-count badge to my favicon."

No account or API key is needed.

## Data

The plugin sends tool requests to favicontools.com: the website URLs you ask it to check, and the source you ask it to turn into icons (a URL, emoji, text or image). Generated icon sets are stored on Cloudflare R2 at unguessable public URLs so the download links keep working. favicontools records which tools are called and whether they succeed, not argument values. It never edits your project on its own. Privacy policy: https://favicontools.com/privacy. Support: https://favicontools.com/contact.

## License

MIT
