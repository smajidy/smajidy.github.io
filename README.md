# Shayan Majidy — personal website

Jekyll source for the GitHub Pages website at https://smajidy.github.io/.

## Content map

| File | Purpose |
| --- | --- |
| `_pages/about.md` | Introduction, research, background (timeline, recent talks and honours), then the full textbook/outreach feature. |
| `_pages/teaching.md` | Separate Teaching page: independent course, mentoring and educational development, with links to the homepage book and film. |
| `_data/publications.yml` | The single source of truth for research-paper titles, authors, publication status, years, citations and paper resources. |
| `_pages/publications.md` | Continuous reverse-chronological bibliography and the separate textbook citation. |
| `_pages/oot-and-aboot.md` | Personal gallery captions and image placement. |
| `_data/images.yml` | Optimised display-image variants and intrinsic image dimensions. |
| `_data/navigation.yml` | Main navigation labels and destinations. |
| `_config.yml` | Identity, social-profile links, share image and build settings. |
| `assets/css/main.css` | Shared responsive styling. |
| `assets/js/site-intro.js` | The opening animation (original 1.75-second choreography). Currently switched off: its include is commented out in `_layouts/default.html`; uncomment it to restore. |
| `assets/js/site-navigation.js` | Active homepage sections and separate-page links; the textbook/outreach feature maps to Home. |
| `CV.pdf` | The downloadable CV. |

The site retains the 860 px desktop column, original typeface declarations and navy palette, 2 pt profile-photo border, 2 pt textbook-cover border, sticky navigation and original opening-animation choreography (1.75 seconds; currently switched off, see `_layouts/default.html`). Display images use WebP derivatives; the originals remain in `images/` unchanged.
