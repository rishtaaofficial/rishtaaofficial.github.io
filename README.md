# Rishtaa Hugo Starter

A responsive, static catalogue website for Rishtaa. It includes a hero presentation, featured gift hampers with prices, occasion links, and WhatsApp enquiry buttons.

## Edit these first

1. Open `hugo.yaml`
   - Replace `919XXXXXXXXX` with your WhatsApp number including country code, digits only. India example: `919876543210`.
   - Replace the Instagram URL.
   - Update the `baseURL` after you create your GitHub repository.
2. Open `data/products.yaml`
   - Change product names, categories, prices, descriptions and image URLs.
   - Set `active: false` to hide a product.
   - Duplicate a product block to add another.
3. Open `data/occasions.yaml` to add/edit occasion categories.
4. Open `assets/css/main.css` to change colours and styling.

## Run locally

Install Hugo Extended, then run:

```bash
hugo server
```

Open the local URL shown in the terminal (usually http://localhost:1313).

## Publish on GitHub Pages

1. Create a GitHub repository, for example `rishtaa`.
2. Upload/push the contents of this folder to the repository's `main` branch.
3. In `hugo.yaml`, set `baseURL` to:
   `https://YOUR-GITHUB-USERNAME.github.io/rishtaa/`
4. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
5. Push your changes. Open the **Actions** tab and wait for the Hugo workflow to finish. The deployed URL will appear in the Pages environment.

For a user/organization site repository named `YOUR-GITHUB-USERNAME.github.io`, use:
`https://YOUR-GITHUB-USERNAME.github.io/`

## Important before launch

- The sample product photos are illustrative remote images. Replace them with your own photos of hampers you can actually make.
- The sample prices and product contents are placeholders. Confirm your costs, stock and delivery charges before accepting orders.
- This is a static catalogue: WhatsApp handles enquiries and orders. There is no cart, online payment, customer database or automatic order management.
- The GitHub Pages workflow deploys the generated `public` folder; do not commit `public`.
