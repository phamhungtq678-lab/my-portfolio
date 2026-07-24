# Personal Portfolio

A responsive personal portfolio website built with HTML, Tailwind CSS, and vanilla JavaScript.

## Features

- Responsive design (mobile-first)
- Dark mode support (class-based strategy)
- Smooth scroll animations and hover effects
- Toast notifications
- Projects showcase with GitHub links
- About Me section with timeline

## Setup & Build

### Prerequisites
- Node.js 16+ and npm

### Installation

1. Install dependencies:
```bash
npm install
```

2. Build Tailwind CSS:
```bash
npm run build
```

### Development

For development with hot reload:
```bash
npm run dev
```

This will watch for changes and automatically rebuild the CSS file at `dist/output.css`.

### Dark Mode

Dark mode is configured using the "class" strategy. To enable dark mode:

1. Add the `dark` class to the `<html>` element:
```html
<html class="dark">
```

2. All Tailwind utilities automatically respect this class. For example:
   - `text-slate-100` applies in light mode
   - `dark:text-slate-100` applies in dark mode

### Project Structure

```
project_porfolio/
├── index.html           # Main HTML file
├── hung.jpg            # Profile image
├── cv.txt              # CV file
├── package.json        # Dependencies and scripts
├── tailwind.config.js  # Tailwind configuration (dark mode: 'class')
├── postcss.config.js   # PostCSS configuration
├── src/
│   └── input.css       # Tailwind input CSS with custom styles
└── dist/
    └── output.css      # Generated Tailwind CSS (auto-generated)
```

## Notes

- The portfolio uses Tailwind's "class" strategy for dark mode, not "media"
- Custom animations and transitions are defined in `src/input.css`
- All JavaScript is vanilla (no external libraries)
