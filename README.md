# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

### Minor documentation update - 2026-02-24

### Minor documentation update - 2026-03-06

### Minor documentation update - 2026-03-24

### Minor documentation update - 2026-03-25

### Minor documentation update - 2026-04-21

### Minor documentation update - 2026-04-23

### Minor documentation update - 2026-04-24

### Minor documentation update - 2026-04-28

### Minor documentation update - 2026-05-11

### Minor documentation update - 2026-05-14

### Minor documentation update - 2026-06-04

### Minor documentation update - 2026-06-11

### Minor documentation update - 2026-06-26

### Minor documentation update - 2026-07-02

### Minor documentation update - 2026-07-08

### Minor documentation update - 2026-07-09

### Minor documentation update - 2026-08-11

### Minor documentation update - 2026-09-09

### Minor documentation update - 2026-09-15

### Minor documentation update - 2026-09-16

### Minor documentation update - 2026-09-18

### Minor documentation update - 2026-10-02

### Minor documentation update - 2026-10-08

### Minor documentation update - 2026-10-13

### Minor documentation update - 2026-11-09

### Minor documentation update - 2026-11-10

### Minor documentation update - 2026-11-13

### Minor documentation update - 2026-11-17

### Minor documentation update - 2026-11-18

### Minor documentation update - 2026-11-20

### Minor documentation update - 2026-12-09

### Minor documentation update - 2026-12-22

### Minor documentation update - 2026-12-25

### Minor documentation update - 2027-01-01
