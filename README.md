# Ridge & Valley Environmental LLC — Website

Professional pest control and wildlife management website for the Northeast Kingdom of Vermont.

## Hosting on GitHub Pages

1. Create a new GitHub repository (e.g. `ridge-valley-environmental` or `yourusername.github.io`).
2. Upload the contents of this folder (or push via git).
3. In the repository settings → Pages:
   - Source: Deploy from a branch
   - Branch: `main` (or `master`) / root
4. Your site will be live at `https://yourusername.github.io/repository-name/` (or the custom domain you configure).

## Local Preview

Open `index.html` in a browser, or run a simple local server:

```bash
# Python
python3 -m http.server 8000

# Then visit http://localhost:8000
```

## Structure

- `index.html` — Home page with pricing and service overview
- `contact.html` — Contact / quote form (demo form — connect to Formspree, Netlify Forms, etc. for production)
- `pests/` — Landing pages for ants, bed bugs, wasps/hornets, seasonal invaders, spiders
- `wildlife/` — Landing pages for rodents, squirrels, raccoons, bats, skunks, woodchucks
- `css/styles.css` — Site styles (green forest theme matching the brand flyer)
- `images/` — Brand assets

## Prices Referenced (from your flyer)

- Quarterlies starting at $105
- Monthlies starting at $60
- Wildlife Services starting at $300
- Exclusion Services starting at $175

## Next Steps You May Want

- Add a real phone number and email to the contact page and footer
- Connect the contact form to a form backend (Formspree, Netlify Forms, Google Forms, etc.)
- Add a custom domain
- Add Google Analytics or similar if desired
- Optimize the flyer image or replace the hero background with a dedicated high-quality photo
- Add more pest pages later if needed (ticks & mosquitoes were excluded per request)

## Excluded (per request)

- Ticks
- Mosquitoes

---

Keeping Vermont Pest Free • Inspect • Control • Protect
