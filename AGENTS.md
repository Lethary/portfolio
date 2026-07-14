# Repository Guidelines

## Project Structure & Module Organization

This repository is a single-page Nuxt 4 portfolio using TypeScript and Tailwind CSS.

- `app/pages/index.vue` contains the only application page and its typing animation.
- `app/config/typingTexts.ts` is the editable source for animated texts and timing values.
- `app/config/theme.css` is the single place for the portfolio color tokens and light/dark themes; `app/assets/css/main.css` defines fonts and global styles.
- `app/layouts/default.vue` and `app/app.vue` provide the minimal Nuxt shell.
- `app/components/` is reserved for reusable Vue components.
- `public/` contains static files such as the favicon and `robots.txt`.
- `nuxt.config.ts` and `package.json` contain framework and build configuration.

Keep new application code under `app/`; do not add additional pages unless the product scope explicitly changes. Update `app/config/theme.css` when changing the visual palette so colors remain centralized.

## Build, Test, and Development Commands

Run commands from the repository root:

```bash
npm install       # Install dependencies
npm run dev       # Start the local Nuxt development server
npm run build     # Create and type-check the production build
npm run generate  # Generate a static site
npm run preview   # Preview the production build locally
```

There is currently no test or lint script configured. Do not run `npm run build` or `npm run generate`; use code inspection and the available development workflow for validation.

## Coding Style & Naming Conventions

Use two-space indentation and TypeScript in Vue `<script setup lang="ts">` blocks. Prefer Vue Composition API patterns, small focused components, and explicit interfaces for configuration data. Use `PascalCase` for component filenames, `camelCase` for variables/functions, and kebab-case for CSS classes. Keep design tokens in `app/config/theme.css` and use the existing `font-heading`, `font-body`, and `portfolio-*` utilities instead of introducing unrelated colors or fonts. Use `@mdi/js` paths for interface icons.

## Testing Guidelines

No testing framework is installed. For UI changes, manually verify the home page at mobile and desktop widths and confirm the typing loop and reduced-motion fallback. Do not run `npm run build` or `npm run generate`.

## Commit & Pull Request Guidelines

The repository currently has only an initial commit, so no established commit convention is visible. Use short, imperative messages such as `Add reduced-motion fallback`. Pull requests should explain the user-visible change, list verification commands, and include screenshots or a short recording for visual updates.

## Security & Configuration Tips

Do not add personal information, secrets, backend services, or credentials. Keep dependencies in `package.json` and commit the corresponding `package-lock.json` changes.
