# Catherine T. Pham — academic website

A plain HTML/CSS site for GitHub Pages. There is no build step: edit the `.html` files directly.

## Files

| File | What it is |
|---|---|
| `index.html` | Home page |
| `research.html`, `publications.html`, `talks.html`, `teaching.html`, `about.html`, `contact.html` | The other pages |
| `assets/style.css` | All colors, fonts and layout (colors are at the top) |
| `Pham_CV.pdf` | The CV every "Download CV" link points to. Replace it with a new file of the same name to update. |

## Publish on GitHub Pages

1. On GitHub, create a new **public** repository. Naming it `<your-username>.github.io` makes the site live at `https://<your-username>.github.io`; any other name puts it at `https://<your-username>.github.io/<repo-name>/`.
2. Choose **Add file → Upload files**, drag in everything in this folder (keep the `assets` folder), and commit.
3. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and save. The site goes live in a minute or two.

## Turn on the contact form (free, about 5 minutes)

The form sends messages through [Formspree](https://formspree.io), so your email address never appears on the site.

1. Create a free Formspree account with your email and make a new form.
2. Copy the form's endpoint — it looks like `https://formspree.io/f/abcdwxyz`.
3. In `contact.html`, replace `https://formspree.io/f/YOUR_FORM_ID` with your endpoint and commit.

Messages, including "Request access" requests from the Talks and Teaching pages, then arrive in your inbox.

## Add your headshot

Upload your photo as `assets/headshot.jpg`, then in `index.html` replace
`<div class="photo-ph">Headshot coming soon</div>` with
`<img src="assets/headshot.jpg" alt="Catherine T. Pham">`.

## Common edits

- **New publication:** copy an `<article class="pub">` block in `publications.html` and edit it. The `data-tags` value controls which filter buttons show it.
- **New talk:** copy a `<div class="talk">` block in `talks.html`. Keep the "Request access" link only on first-authored talks.
- **After the job market:** delete the line `<p class="pill">On the 2026–27 academic job market</p>` in `index.html`.
