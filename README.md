# Charles on Long Island home value pages

Private landing pages for postcard QR codes. Each approved property gets its own page at:

```
https://kkcharles-debug.github.io/homevalue/v/<unguessable-slug>/
```

Example: `https://kkcharles-debug.github.io/homevalue/v/k7q3-north-babylon/`

The root page is a general “Free Home Value” landing page. It does not list properties.

## Add a property page (after K. approves it)

1. Pick an unguessable slug. Do not use only the street address (for example, prefer `k7q3-22-dollard` over `22-dollard-dr`).
2. From the local kit, copy a built page folder into this repo:

   ```
   v/<unguessable-slug>/index.html
   v/<unguessable-slug>/assets/   (hero, logo, fonts)
   ```

   The page uses relative `assets/` paths, so keep `assets` next to `index.html`.
3. Do not publish a page until K. has approved that exact property. Do not publish pages for homes that have already sold to a new owner, unless he specifically asks.
4. Commit and push to `main`. GitHub Pages usually updates within a minute or two.
5. Point that postcard’s QR code at:

   `https://kkcharles-debug.github.io/homevalue/v/<unguessable-slug>/`

   The postcard builder reads this base URL from `qr-config.txt` next to `build_postcard.py`.

## Privacy

This repo is public (required for free GitHub Pages). Property pages include a home photo and address, so:

- Use unguessable slugs.
- Keep the `noindex` meta tag on every page.
- `robots.txt` already disallows crawlers; that is a request, not a lock.

## Form backend

Each property page ships with `action="FORM_ACTION"`. Until a real endpoint is set (GoHighLevel form embed is preferred, so leads land in the CRM), the form stays in demo mode and does not send data.
