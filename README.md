# TesoroBuilds.com

A one-page site with Tesoro's contact buttons and social links. Built with Hugo.

**Why:** give every Tesoro social profile one link that leads to a way to contact us.

This repo is public. Keep client names, plans and internal notes out of it, including commit messages.

## Edit It

- Links, phone, email and wording: `hugo.yaml`
- Logo: `assets/logo.svg`, and `assets/logo-white.svg` for the dark header
- Browser tab icon: `assets/icon.png`. Share preview image: `static/share-building.jpg`

**Buttons:** four at most. Extra ones become small links on their own.

**Turn on booking, texting, the guide or analytics:** each has its own setting in `hugo.yaml`, with a note on what it changes.

**Add a short link for a post:** copy a line under `shortlinks` in `hugo.yaml` and change the name and address. `name: "adu"` becomes `tesorobuilds.com/adu`.

**Preview on your computer:** run `hugo server`, then open the address it prints.

Every change saved to `main` republishes the site.

## Rules

- Wording comes from Tesoro's approved company facts. Copy it exactly.
- The license line stays on the page.

## Sources

- Button icons and header drawing: Tesoro's own website set (bold rounded style)
- Social icons: Font Awesome Free brands, CC BY 4.0, https://fontawesome.com
- Font: Poppins, SIL Open Font License, `assets/fonts/LICENSE-Poppins.txt`
- Setup adapted from https://github.com/jlukerobinson/lukerobinson.net
