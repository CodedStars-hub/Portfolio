# Portfolio

Personal portfolio website for [CodedStars-hub](https://github.com/CodedStars-hub), built with **HTML**, **CSS**, and **JavaScript**.

## Tech Stack

- **Markup:** HTML5
- **Styling:** Vanilla CSS3 (with CSS Custom Properties)
- **Scripting:** Vanilla JavaScript (ES Modules)
- **Linting & Formatting:** ESLint + Prettier
- **CI:** GitHub Actions (`.github/workflows/ci.yml`)

## Getting Started

You can open `index.html` directly in your browser, or use the local dev server:

1. **Install dev dependencies:**

   ```bash
   npm install
   ```

2. **Start the local development server:**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Script                 | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| `npm run dev`          | Serve the site locally on port 3000                    |
| `npm run lint`         | Run ESLint checks on JavaScript files                  |
| `npm run lint:fix`     | Auto-fix ESLint issues                                 |
| `npm run format`       | Format HTML, CSS, JS, and Markdown files with Prettier |
| `npm run format:check` | Check formatting without modifying files               |

## Project Structure

```text
├── .github/            # CI workflows and issue/PR templates
├── .vscode/            # Recommended editor settings and extensions
├── assets/
│   ├── fonts/          # Custom web fonts
│   ├── icons/          # SVG icons and favicons
│   └── images/         # Portfolio images and media
├── css/
│   ├── reset.css       # Base CSS reset
│   ├── variables.css   # Theme tokens (colors, typography, spacing)
│   └── styles.css      # Main stylesheet
├── js/
│   └── main.js         # Main JavaScript entry point
└── index.html          # Main HTML document
```

## License

This project is licensed under the [MIT License](./LICENSE).
