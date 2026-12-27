# Antarman website

Website for Antarman, a mental health clinic.

## What's on it

- Home, about, activities and fee schedule pages.
- Doctor and clinic profiles.
- A blog on depression, stress and therapy.
- Forms for booking an appointment, an online consultation and feedback.
- An internship page.

## Stack

Astro 4, React, TypeScript and Tailwind CSS. Hosted on Netlify with Node 20.

## Run it

```bash
npm install
npm run dev      # http://localhost:4321
npm run build
npm run preview
```

## Editing the content

Most text lives in Markdown files, so you can change it without touching the pages:

| Folder | What it holds |
|---|---|
| `src/content/about` | Mission, meaning and contact text |
| `src/content/blogs` | Blog posts |
| `src/content/clinics` | Locations and the fee schedule |
| `src/content/doctors` | One file per doctor |
| `src/content/home-service`, `home-media` | Home page sections |
