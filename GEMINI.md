# Simple Developer Portfolio

## Overview
A fast, professional portfolio website built with SvelteKit and Tailwind CSS. Designed with a social media profile aesthetic and a "software developer" vibe (dark mode, clean typography).

## Tech Stack
- **Framework**: SvelteKit (Vite-based)
- **Styling**: Tailwind CSS (with custom configuration for Shadcn-like colors)
- **Icons**: Lucide Svelte
- **Language**: TypeScript

## Key Features
- **Profile Card**: Avatar, Bio, Social Links
- **Skills Section**: Badge-style skill tags
- **Projects Grid**: Showcase of work with tech stack tags
- **Dark Mode**: Default theme
- **Responsive**: Mobile-first design

## Project Structure
- `src/routes/+page.svelte`: Main landing page with all content.
- `src/routes/+layout.svelte`: Root layout (imports global CSS).
- `src/app.css`: Global styles and Tailwind directives.
- `src/app.html`: HTML shell with dark mode class.
- `tailwind.config.js`: Tailwind configuration.

## Setup & Run
1. `npm install`
2. `npm run dev`

## Deployment
Ready for deployment to Vercel, Netlify, or static hosting (requires adapter change for static).
Currently uses default adapter (auto).
