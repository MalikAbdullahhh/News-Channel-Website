# News Website Template (HTML, CSS, JavaScript & Bootstrap)

A free, responsive **news website template**: a news channel / news portal front end built with HTML, CSS, JavaScript and Bootstrap 4. It has a breaking-news ticker, story grids, video news, category, article, blog and contact pages.

**Live demo:** https://news-channel.fluxwright.co

[![News website template home page with breaking-news ticker](https://news-channel.fluxwright.co/assets/img/og-image.jpg)](https://news-channel.fluxwright.co)

This is a responsive news website template for students and developers who need a ready-made online newspaper or news channel UI. Abdullah Malik at [Fluxwright](https://www.fluxwright.co) deployed it, based on a free [Colorlib](https://colorlib.com) template. The contact form sends real email; everything else is static front-end code with sample stories.

## Features

- **Home page**: trending/breaking-news bar, featured story slider, "What's New" tabbed grid, weekly news carousels and an HTML5 video news section
- **Category** page with a tabbed story grid
- **Latest news** article page with sidebar
- **Blog** and **blog details** pages with comments and sidebar widgets
- **About**, **contact** (working form) and **UI elements** pages
- Responsive layout, sticky header, SlickNav mobile menu, WOW.js animations

| Page | Live URL |
|---|---|
| Home + FAQ | https://news-channel.fluxwright.co/ |
| Category | https://news-channel.fluxwright.co/categori |
| Latest news (article) | https://news-channel.fluxwright.co/latest_news |
| Blog | https://news-channel.fluxwright.co/blog |
| Blog details | https://news-channel.fluxwright.co/blog_details |
| About | https://news-channel.fluxwright.co/about |
| Contact | https://news-channel.fluxwright.co/contact |
| UI elements | https://news-channel.fluxwright.co/elements |

## How it works

Each page is a static HTML file styled by `assets/css/style.css` (SCSS sources in `assets/scss/`). jQuery plugins in `assets/js/` power the sliders (Owl Carousel, Slick), popups (Magnific Popup), animations (WOW.js) and mobile menu (SlickNav). The contact form (`contact.html`) uses `assets/js/fw-contact.js` to post messages to the Fluxwright mail relay, which emails them. To publish real articles, connect the templates to a CMS or news API.

## Tech stack

- HTML5, CSS3, SCSS
- Bootstrap 4, jQuery
- Owl Carousel, Slick, Magnific Popup, WOW.js, SlickNav, Nice Select
- Flaticon, Themify and Font Awesome icons; Barlow + Roboto fonts
- Hosting: Cloudflare Workers static assets (`wrangler.jsonc`)

## Getting started

```bash
git clone https://github.com/MalikAbdullahhh/News-Channel-Website.git
cd News-Channel-Website
# open index.html in a browser, or serve the folder:
npx serve .
```

Deploy to Cloudflare Workers with `npx wrangler deploy` (config on the `cloudflare-revamp` branch).

## FAQ

**What is this news website template?**
It is a free, responsive news website template built with HTML, CSS, JavaScript and Bootstrap 4. It recreates the front end of a news channel or online newspaper.

**Which pages are included in the news portal template?**
Home, about, category, latest news (article), blog, blog details, contact and a UI elements page.

**Does the contact form work?**
Yes. The contact form is wired to the Fluxwright mail relay (`fw-contact.js`), so messages from the live demo are delivered by email.

**What is the news website built with?**
HTML5, CSS3/SCSS, Bootstrap 4, jQuery, Owl Carousel, Slick, Magnific Popup, WOW.js, SlickNav and HTML5 video.

**Can I use this news website template for my own project?**
Yes, as a learning project or starting point. The original design is a free Colorlib template licensed under CC BY 3.0, so keep the Colorlib credit in the footer and replace the sample stories, photos and adverts with your own content.

**How do I run the news website locally?**
Open `index.html` in a browser or serve the folder with any static server. No build step or database is needed.

## Credits and licence

Thank you for using our template! For more awesome templates please visit https://colorlib.com/wp/templates/

The original template is by [Colorlib](https://colorlib.com) and licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Copyright information for the template can't be altered/removed unless you purchase a license. More information about the license is available here: https://colorlib.com/wp/licence/

---

Built by [Abdullah Malik](https://abdullahmalik.work) · [Fluxwright](https://www.fluxwright.co)
