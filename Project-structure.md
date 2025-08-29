# ☝ tl;dr

## General rules
* Use _absolute_ imports.
* Use TypeScript with strict typing.
* Follow ESLint and Stylelint rules as configured.
* Use Module-Oriented Architecture
  * Each feature or module should be self-contained.
  * Components, hooks, types, styles related to a feature can be colocated or grouped.
  * Related styles, tests, and subcomponents live inside the component folder.
* Use SVG React components for icons.
* Forms use Formik + Yup with typed props. 

**Right:**

```ts
import Login from 'components/Login';
import { useAuth } from 'hooks/useAuth';
```

```
components/
  Login/
    Form/
      index.tsx
      index.module.scss
      types.ts
    index.tsx
    index.module.scss
    types.ts
hooks/
  useAuth/
    index.ts
    types.ts
```

**Wrong:**

```ts
import LoginForm from '../../../../../components/Login/index.tsx';
```

```
components/
  LoginForm/
    form.tsx
  Login/
    index.tsx
  login.scss
types/
  login.ts
styles/
  login.scss
```
---

### 🤓 Nerd-Friendly

<details>
  <summary>Structure example</summary>

```
src/
├── api/                  # API layer: gql queries, REST calls, types
│   └── user/
│       ├── gql.ts
│       ├── index.ts
│       └── types.ts
├── assets/               # Static assets (SVGs, images, fonts)
├── components/           # React components organized by feature/module
│   ├── Aside/
│   │   ├── Menu/
│   │   │     ├── index.tsx
│   │   │     ├── index.module.scss
│   │   │     └── types.ts
│   │   ├── index.tsx
│   │   ├── index.module.scss
│   │   └── types.ts
│   └── Home/
│       ├── index.tsx
│       ├── index.module.scss
│       └── types.ts
├── constants/            # Constants and enums (API URLs, links, navigation, roles, error messages)
│   ├── api.ts
│   ├── links.ts
│   ├── navigation/
│   │   ├── config.tsx
│   │   ├── index.tsx
│   │   └── pages.tsx
│   └── roles/
│       ├── index.ts
│       └── types.ts
├── context/              # React Contexts and Providers
│   └── Auth/
│       ├── Provider/
├       |   └── index.tsx
│       ├── hook.ts
│       ├── index.ts
│       └── types.ts
├── styles/               # Global styles, variables, mixins, layout, modals
│   ├── index.scss
│   ├── layout.scss
│   ├── modals.scss
│   └── variables/
│       ├── colors.scss
│       ├── palette.scss
│       └── z-indexes.scss
├── App.tsx               # Root React component
├── main.tsx              # ReactDOM entry point
└── vite-env.d.ts         # Vite environment typings
```
</details>

<details>
  <summary>Folders description</summary>

#### `/`
- `.nvmrc` - Node version specification.
- `package.json` & `package-lock.json` - Dependencies and scripts.
- `.env.tpl` - Template for environment variables.
- `.gitignore` - Git ignore rules, including ignoring build output, node_modules, IDE files, logs, etc.
- `vite.config.ts` - Vite configuration with plugins and proxy setup.
- `index.html` - HTML entry point with fonts and base styles.
- `.stylelintrc` - Stylelint configuration for SCSS.
- `eslint.config.js` - ESLint configuration with TypeScript, React, import sorting, accessibility, and stylistic rules.
- `tsconfig.json` - TypeScript configuration.

---
#### `api/`
- Contains API calls and GraphQL queries.
- Each API domain (e.g., `user`) has its own folder with:
  - `gql.ts` - GraphQL queries/mutations as strings.
  - `index.ts` - API functions using Axios or helper libraries.
  - `types.ts` - Types for API request/response data.

---
#### `assets/`
- Contains static assets like SVG icons, images, fonts, etc.
- SVGs imported as React components using `?react` suffix.

---
#### `components/`
- Organized by feature or UI module.
- Each component has its own folder with:
  - `index.tsx` - main component file.
  - `index.module.scss` - scoped styles.
  - `types.ts` - component-specific TypeScript types.
  - Subcomponents in nested folders (e.g., `Aside/Logo`).
- Use SCSS modules for styles.

---
#### `constants/`
- Store all constants, enums, etc.
- Use descriptive names and group related constants.

---
#### `context/`
- Each context has:
  - `index.ts` - context creation with default state.
  - `Provider/` - context provider component with logic.
  - `hook.ts` - custom hook for consuming context.
  - `types.ts` - context types and interfaces.

---
#### `styles/`
- Global styles imported in `index.scss`.
- Use SCSS variables for colors, fonts, z-indexes, etc.
- Use SCSS modules for component styles.
- Keep global styles minimal and layout-related.
- Variables organized in `variables/` folder. 
- Use stylelint with SCSS config.
</details>
