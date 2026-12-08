# ESLint Rules

An ESLint configuration for React and TypeScript projects. It lints JavaScript, TypeScript, JSX, and JSON, sorts imports, and flags unused imports.

## Setup

Requires pnpm and either Node.js 22.13 or later in the 22.x series, or Node.js 24 or newer.

Install the configuration and ESLint from your project root.

```sh
pnpm add -D github:khiskam/eslint-rules eslint@^10 @eslint/js@^10
```

Create `eslint.config.mjs`.

```js
export { default } from "eslint-rules";
```

Run ESLint.

```sh
pnpm exec eslint .
```
