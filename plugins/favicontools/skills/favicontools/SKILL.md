---
name: favicontools
description: Use when the user asks to check, fix, create, replace or install a favicon, app icon, Apple touch icon, PWA or maskable icon, or web manifest; when a favicon is missing, stale or not showing in the browser or Google; or when they want an unread count, status dot or loading spinner in the browser tab.
---

# Favicon and app icon workflow

Treat "favicon", "app icon", "website icon", "Apple touch icon" and "PWA icon" as parts of one web icon setup. These steps use the Favicon & App Icons MCP server's tools.

1. **Audit first when there is a live site.** If the user names a deployed website or says an icon is missing, stale, broken or absent from search results, call `check_favicon` with the URL or domain. Report the score and the most important missing items. Skip it for localhost, private IPs and intranet hosts.
2. **Pick a source.** `generate_iconset` accepts the site's own URL (its logo is used), an image URL, a base64 image, an emoji, `text:Name` for a letter tile, or an Iconify name. Call `search_icons` only when the user has no artwork and wants options.
3. **Generate.** Call `generate_iconset`. Pass `variantType: "none"` unless the project has separate staging or dev sites.
4. **Install.** The tool returns hosted download links and a `<head>` snippet; it does not write into the project. When you have filesystem access, download every file into the framework's public or static folder, apply the head tags or metadata, and keep any unrelated existing metadata. If the user only wants the tags and manifest, call `get_favicon_snippet` with their framework instead of generating.
5. **Verify.** After the site is deployed, call `check_favicon` again. Never say the site is fixed only because files were generated.

For a notification badge, unread count, status dot or busy spinner on the tab icon, call `get_favicon_badge_snippet` and add the returned script to the site.

These are web assets. Do not present them as native App Store or Play Store submission packages.
