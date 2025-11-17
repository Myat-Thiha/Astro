# Astro Tech Blog

A modern, performance-focused tech blog built with Astro to demonstrate static site generation with minimal JavaScript.

## Features

- 🚀 Built with Astro for optimal performance
- 📝 Content Collections for type-safe blog posts
- 🎨 Reusable components and layouts
- 🌙 Minimal JavaScript footprint
- 📱 Responsive design
- ⚡ Lightning-fast static site generation

## Project Structure

```
/
├── public/          # Static assets
├── src/
│   ├── components/  # Reusable Astro components
│   ├── content/     # Content collections (blog posts)
│   ├── layouts/     # Layout components
│   ├── pages/       # Page routes
│   └── styles/      # Global styles
└── package.json
```

## Commands

| Command           | Action                                       |
|-------------------|----------------------------------------------|
| `npm install`     | Install dependencies                         |
| `npm run dev`     | Start dev server at `localhost:4321`         |
| `npm run build`   | Build production site to `./dist/`           |
| `npm run preview` | Preview built site locally                   |

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser to `http://localhost:4321`

## Building for Production

```bash
npm run build
```

The static site will be generated in the `./dist/` directory.
