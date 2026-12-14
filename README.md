# giorgiomessina.eu

Personal portfolio of Giorgio Messina, live at [giorgiomessina.eu](https://giorgiomessina.eu).

Built with [Astro](https://astro.build), [Tailwind CSS](https://tailwindcss.com) and a single React island for the contact form. Deployed on Cloudflare.

## Project structure

```text
/
├── public/
│   ├── assets/          # project slides (PDF) and logos
│   ├── favicon.svg
│   ├── robots.txt
│   └── sitemap.xml
└── src/
    ├── components/      # page sections, badges, cards, Snowflake widget, contact form
    ├── data/            # education, academic projects and side projects
    ├── layouts/
    │   └── Layout.astro # <head>, SEO/social meta, header, Snowflake widget
    └── pages/
        └── index.astro  # the single page
```

Most content changes only need an edit in `src/data/`:

- `education.ts`: the education timeline in the About section
- `universityProjects.ts`: the Academic Projects cards (set `unavailable: true` when the slides can't be published)
- `websites.ts`: the Websites & Side Projects cards

## Features

- **Contact form**: `src/components/ContactForm.tsx` sends messages through [EmailJS](https://www.emailjs.com).
- **Tor Snowflake**: `src/components/SnowflakeWidget.astro` embeds the official [Snowflake](https://snowflake.torproject.org/) widget, so a visitor's browser can act as a temporary proxy for censored users.

## Commands

| Command           | Action                                       |
| :---------------- | :------------------------------------------- |
| `npm install`     | Install dependencies                         |
| `npm run dev`     | Start the dev server at `localhost:4321`     |
| `npm run build`   | Build the production site to `./dist/`       |
| `npm run preview` | Preview the build locally                    |
