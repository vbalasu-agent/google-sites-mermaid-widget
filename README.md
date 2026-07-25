# Google Sites Mermaid Widget

A pasteable Mermaid diagram renderer for Google Sites.

The widget adds:

- a prefilled Mermaid code textarea
- a **Render diagram** button
- a diagram output area directly above the code
- CDN-loaded styles and scripts

## Deploy To Any Google Account

1. Sign in to the destination Google account.
2. Open `https://sites.new`.
3. Create a blank Google Site.
4. Add a page heading, for example `Hello World`.
5. In the right sidebar, choose **Insert**.
6. Click **Embed**.
7. Choose **Embed code**.
8. Paste the full contents of [`mermaid-widget.html`](./mermaid-widget.html).
9. Click **Next**.
10. Click **Insert**.
11. Click **Publish** and choose a URL slug.

## Notes

- New Google Sites does not provide a supported API for editing/importing/publishing page content.
- This package is intentionally a copy-paste embed so it can be deployed from any Google account.
- The widget loads Mermaid and Pico CSS from jsDelivr CDN.

## Live Example

https://sites.google.com/view/hello-world-vb-agent-20260725
