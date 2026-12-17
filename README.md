# CyberNet website

The whole site is a single file, `index.html`. It has no build step, so it can be hosted on GitHub Pages as is.

## Adding a blog post

1. Open `index.html` and search for `const POSTS = [`.
2. Copy one whole post entry, from `{` to `},`, and paste it at the top of the list. The newest post goes first.
3. Change the fields. The newest post (the first in the list) becomes the lead story on the blog's front page. Every post is laid out as a front page of *The CyberNet Dispatch* automatically: masthead, issue number (counted from the bottom of the list), picture with a caption, columns, an "Also in this issue" column listing your other posts, and a spinning reveal when it opens. You don't need to design anything.

4. The fields:

| Field | What to put |
|---|---|
| `slug` | A short id with lowercase letters, numbers and hyphens, such as `okta-breach-2026`. It becomes the post's link: `yoursite.com/#post-okta-breach-2026`. |
| `title` | The headline. |
| `date` | Written as you want it shown, such as `5 January 2027`. |
| `tag` | A topic label, such as `Vulnerability`, `Dark web`, `Stolen credentials` or `Social engineering`. It is printed in red above the headline. |
| `read` | Reading time, such as `4 min read`. |
| `summary` | One or two sentences. It is the front-page text on the card and the italic standfirst under the headline. |
| `image` | Optional. A photo for the post: a web address, or a file you upload next to `index.html`, such as `images/okta.jpg`. It is printed in black and white with a newsprint dot pattern so it matches the paper. Leave it as `''` to use the built-in drawing for the topic (key and padlock, hooded figure, server, telephone). Only use photos you have the rights to, and say where they came from in `credit`. |
| `caption` | The italic line under the picture. |
| `credit` | Small text after the caption, such as `Photo: Unsplash / Jane Doe`. |
| `facts` | Optional. Shown in a "By the numbers" box. Up to three key figures as `['number', 'label']` pairs. Delete the line if you don't need it. |
| `quote` | Optional. A short line from the article, shown as a big pull quote. |
| `timeline` | Optional. Key dates as `['date', 'what happened']` pairs, shown as a timeline at the end. |
| `steps` | Optional. The attack step by step, such as `['Stolen password', 'No MFA', 'Ransomware']`, shown as a diagram under "How it happened". |
| `body` | The article, one paragraph per item. Start an item with `## ` to make a heading, or with `- ` to make a bullet point. |
| `sources` | A list of `['Link text', 'https://...']` pairs, shown at the end. |

Text inside single quotes must not contain an unescaped `'`. Write it as `\'`, for example `'the company\'s network'`.

## Languages

The site picks the visitor's language automatically from their browser settings and falls back to English. Visitors can also switch languages with the globe menu in the top bar, and the site remembers their choice.

Supported languages: English, Spanish, French, German, Portuguese, Italian, Dutch, Arabic (shown right to left), Chinese and Japanese.

All translations are in `i18n.js`. The English list and each language list line up item by item, so to change a translation, edit the item at the same position in that language's list. Blog posts are in English only for now.

Upload `i18n.js` together with `index.html` when you publish the site.

## Clients

The "Current clients" strip under the top banner comes from the `CLIENTS` list in `index.html` (search for `const CLIENTS`). Only list a client after they have agreed in writing. To hide the strip, empty the list (`const CLIENTS=[];`) or delete the section between the `<!-- CLIENTS -->` comments.

## Client badges

The `badges` folder has the badges to send to clients for their websites:

- `cybernet-badge-silver.svg` and `cybernet-badge-silver-512.png` / `-256.png` for the $750 Intelligence plan.
- `cybernet-badge-gold.svg` and `cybernet-badge-gold-512.png` / `-256.png` for the $1,500 Intelligence and Guided Fixes plan.

They read "Protected by CyberNet · Threat monitoring", not "certified". Upload the `badges` folder with `index.html`, because the pricing cards show the SVGs.

## Logo and brand

- `logo/` holds the nav logo (`cybernet-logo-horizontal-dark.svg`), the icon used on phones and in the "Why the swallow" section, and the favicons (`cybernet-app-icon*.svg/png`). Source files live in `../cybernet-logo/final/`.
- Palette is black and red: background `#0a0a0b`, brand red `#ff2a3d`, lighter red `#ff4d5e`, white text.
- The "Why the swallow" section sits right after the clients strip (`id="why-swallow"`).
