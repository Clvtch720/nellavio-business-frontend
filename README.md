# Nellavio Business Frontend

A responsive Next.js 16 dashboard for Nellavio business workflows, built with React 19, TypeScript, Tailwind CSS 4, and Shadcn UI.

## Overview

This project provides a dashboard interface with authentication screens, navigation, reusable components, forms, tables, charts, internationalization, themes, and error pages.

## Tech Stack

- Next.js 16 and React 19
- TypeScript
- Tailwind CSS 4
- Shadcn UI and Radix UI
- Zustand
- Recharts
- Next Intl
- Vitest and React Testing Library
- Storybook

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm

### Installation

```bash
git clone https://github.com/Clvtch720/nellavio-business-frontend.git
cd nellavio-business-frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Fix ESLint issues |
| `npm run type-check` | Run TypeScript checks |
| `npm run test` | Run tests once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run test:coverage` | Generate a test coverage report |
| `npm run format` | Format source files |
| `npm run format:check` | Check source formatting |
| `npm run storybook` | Start Storybook on port 6006 |

## Project Structure

```text
src/
├── app/          # Next.js App Router pages and layouts
├── assets/       # Icons and shared visual assets
├── components/   # Layout, authentication, and reusable UI components
├── config/       # Navigation and application defaults
├── hooks/        # Custom React hooks
├── i18n/         # Internationalization configuration
├── services/     # Application providers
├── store/        # Zustand stores
├── styles/       # Global styles and themes
├── tests/        # Test setup and test utilities
└── utils/        # Shared helper functions
```

## Development

Before submitting changes, run:

```bash
npm run lint
npm run type-check
npm run test
npm run build
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Licensed under the [MIT License](license).
