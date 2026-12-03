# BYTECORE Official Website

Responsive static publisher website for BYTECORE.

## Cloudflare Pages deployment

1. Open Cloudflare Dashboard → Workers & Pages → Create application → Pages → Connect to Git.
2. Connect GitHub account `Pecas27skr` and select repository `bytecore-legal`.
3. Production branch: `main`.
4. Framework preset: None.
5. Build command: leave blank (or use `exit 0`).
6. Build output directory: `.` (repository root).
7. Select Save and Deploy.

No build dependencies are required. Cloudflare serves the static HTML, CSS and SVG files directly.

## Important

- Do not add wallet-connect buttons to this informational website.
- The mobile app and its blockchain backend are separate from this static website.
- Review legal details and actual data-provider configuration before relying on the policies as legal advice.
- After deployment, use the actual `*.pages.dev` production URL as the Publisher Website in the Solana Publisher Portal.
