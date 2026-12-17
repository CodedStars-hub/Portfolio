# Portfolio

Personal portfolio website for [CodedStars-hub](https://github.com/CodedStars-hub), built with Next.js, TypeScript, and Tailwind CSS.

## Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) (App Router)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Linting & Formatting:** ESLint + Prettier (`prettier-plugin-tailwindcss`)
- **CI:** GitHub Actions (`.github/workflows/ci.yml`)

## Getting Started

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Configure environment variables (optional):**

   ```bash
   cp .env.example .env.local
   ```

3. **Start the development server:**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Script                 | Description                              |
| ---------------------- | ---------------------------------------- |
| `npm run dev`          | Start the local development server       |
| `npm run build`        | Build the production application         |
| `npm run start`        | Start the production server              |
| `npm run lint`         | Run ESLint checks                        |
| `npm run lint:fix`     | Auto-fix ESLint issues                   |
| `npm run format`       | Format all files with Prettier           |
| `npm run format:check` | Check formatting without modifying files |
| `npm run typecheck`    | Run TypeScript compiler type checking    |

## Project Structure

```text
├── .github/            # CI workflows and issue/PR templates
├── .vscode/            # Recommended editor settings and extensions
├── public/             # Static assets (images, icons, fonts)
└── src/
    ├── app/            # Next.js App Router pages, layouts, and styles
    ├── components/     # Reusable UI components
    ├── data/           # Portfolio content (projects, experience, skills)
    ├── lib/            # Utility functions and helpers
    └── types/          # Shared TypeScript types
```

## License

This project is licensed under the [MIT License](./LICENSE).
