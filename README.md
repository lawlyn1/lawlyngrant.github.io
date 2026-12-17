# lawlyngrant.uk

Minimalist, resume-formatted static portfolio for `lawlyngrant.uk`.

## Customizing

1. **LinkedIn URL:** Open `index.html` and replace `https://www.linkedin.com` in the header `<nav>` with your LinkedIn profile URL (e.g. `https://www.linkedin.com/in/your-handle`).
2. **Adding projects or resume sections:**
   - Add more `<li>` entries inside `<ul class="project-list">` in `index.html` to link additional subdomains or projects.
   - Uncomment the `Experience`, `Education`, and `Skills` blocks at the bottom of `<main>` in `index.html` when you are ready to expand into a full CV—their styles are already included in `styles.css`.

## Deploying (GitHub Pages)

The apex domain `lawlyngrant.uk` already points its `A` records to GitHub Pages, while subdomains such as `pantry.lawlyngrant.uk` are configured via separate `CNAME` records in Porkbun and will not be affected.

1. Push this directory to a GitHub repository.
2. In the repository's **Settings → Pages**, set the source to deploy from your default branch (`/` root).
3. The included `CNAME` file (`lawlyngrant.uk`) and `.nojekyll` file configure GitHub Pages to serve this static site at `https://lawlyngrant.uk` without touching any subdomains.
