# Portfolio & Biography Website

This is a fast, professional portfolio website built with **SvelteKit** and **Tailwind CSS**.
It features a modern, dark-themed design inspired by social media profiles and software developer aesthetics.

## Features

- **Profile Section**: Avatar, name, role, bio, and social media links.
- **Skills Badge List**: Showcase your technical skills.
- **Project Grid**: Highlight your best work with descriptions and tech stacks.
- **Responsive Design**: Looks great on mobile and desktop.
- **Dark Mode**: Default developer-friendly theme.

## Customization

1.  **Edit Content**: Open `src/routes/+page.svelte` and modify the `user`, `skills`, and `projects` objects at the top of the script section.
2.  **Change Colors**: Edit `src/app.css` to adjust the CSS variables for the theme.
3.  **Add Images**: Place your images in the `static/` folder and reference them like `/my-image.jpg`.

## Development

Run the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

## Tech Stack

- [SvelteKit](https://kit.svelte.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Lucide Icons](https://lucide.dev/)