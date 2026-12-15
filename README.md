# Sitemaker Pro

A website that creates websites. Fill in a form, watch a finished one-page site appear in a live preview, then copy the code and publish it anywhere.

It is a single HTML file. No build step, no install, no server, no account.

## What it does

You describe a business or a person. Sitemaker Pro turns that into a clean, responsive, ready-to-publish website.

**Content you can add**

- Site name, tagline, about text
- Services list
- Pricing cards
- A customer quote
- Questions and answers (FAQ)
- Gallery of up to 6 photos
- Optional cover photo
- Address (with an "Open in Maps" link) and opening hours
- Email, phone/WhatsApp, Instagram

**Looks you can choose**

- 3 templates: Studio, Bold, Elegant
- Any accent colour (colour picker or quick swatches)
- 4 font options: Match template, Clean, Classic, Rounded
- Light or dark website
- Turn any section on or off
- Optional sticky top menu and floating WhatsApp button

**Helpers**

- 7 ready-made examples: Bakery, Portfolio, Salon, Tutor, Restaurant, Gym, Clinic
- Start blank
- Live preview with a phone-width view
- Code tab and one-click Copy code
- Your work is saved automatically in your browser (photos are not saved)

## Quick start

1. Open `sitemaker-pro.html` in any modern browser (double-click it).
2. Pick an example, or choose **Start blank**.
3. Edit the text, choose a template and colour, and switch sections on or off.
4. Click **Copy code**.
5. Paste it into a new file named `index.html`.

## Publishing the website you made

The output is one self-contained `index.html` file, so any static host works.

- **Netlify Drop:** go to `app.netlify.com/drop` and drag your `index.html` onto the page. You get a public link.
- **GitHub Pages:** put `index.html` in a repository and turn on Pages in the repository settings.
- **Any web host:** upload `index.html` to the site's public folder.

## Input formats

| Field | Format | Example |
| --- | --- | --- |
| Services | One per line | `Sourdough loaves` |
| Pricing | `name \| price \| note`, one per line | `Weekly box \| ₹750 \| Bread, pastry, jam` |
| Questions and answers | `question \| answer`, one per line | `Do you deliver? \| Yes, within 5 km.` |
| Opening hours | One per line | `Mon to Sat: 9 am to 6 pm` |
| Phone / WhatsApp | With country code | `+919800000000` |
| Instagram | Username, with or without `@` | `harbourbakery` |

If you leave a field empty, its section or button is left out of the website.

## How it works

Everything lives in `sitemaker-pro.html`.

| Part | What it does |
| --- | --- |
| `EX` | The example data (Bakery, Portfolio, and so on). Add your own example here. |
| `build()` | Reads the form and returns the full HTML of the generated website, with its own CSS inlined. |
| `render()` | Runs `build()`, updates the preview iframe and the Code tab, and saves your work. |
| `save()` / `restore()` | Store and reload your work using `localStorage` (key: `sitemaker-pro`). |
| `shrink()` | Resizes uploaded photos in the browser and embeds them in the website as data URLs. |

To add an example, copy one entry in `EX`, change the text, and set `tpl` to `studio`, `bold` or `elegant`. A button for it appears automatically.

## Good to know

- **Photos make the file bigger.** They are resized before being embedded, but 6 gallery photos plus a cover will still produce a large `index.html`.
- **Photos are not autosaved.** Text and settings are. Upload photos again after a refresh.
- **Copy may be blocked** in some embedded views. If so, the Code tab opens with the code selected: press Ctrl+C or Cmd+C.
- **Fonts.** The builder page loads Bricolage Grotesque from Google Fonts. The websites it creates use system fonts only, so they load fast and need nothing external.
- **One page only.** The output is a single page with anchor links between sections.
- **Autosave is per browser.** Another device or browser starts fresh.

## Ideas for next

- Multi-page websites (Home, About, Contact)
- Download as a ZIP
- Accounts and saved sites
- Custom domains and one-click publishing
- More templates and section types

## Licence

Add your licence here.
