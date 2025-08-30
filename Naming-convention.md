# ☝ tl;dr

* Exported constants use `UPPER_SNAKE_CASE`; local constants use `camelCase`, enums use `PascalCase`.
* Prefix boolean variables and functions with `is`, `has`, `can`, `should`, etc.
* Use verbs or verb phrases that clearly describe the action in functions name.
* Always prefer descriptive and meaningful names over short or vague ones.
* Avoid abbreviations unless they are well-known acronyms.
* Use the same vocabulary for the same type of variable.
* Avoid generic names like `handleClick` without context.
* Component names are PascalCase.
* For React components and providers, always use folder + `index.tsx` pattern for better import paths and scalability.
* Component names reflect their folder structure and purpose and use concatenated folder names as prefixes.
* Use **camelCase** starting with `use` prefix for custom React hooks.

## Summary table
| Item                        | Naming Convention                 | File Naming Example       |
|-----------------------------|-----------------------------------|---------------------------|
| Exported Constants          | UPPER_SNAKE_CASE                  | `constants.ts`            |
| Local Constants/Variables   | camelCase                         |                           |
| Enum                        | PascalCase                        |                           |
| Functions                   | camelCase (verbs)                 |                           |
| Boolean Variables/Functions | Prefix with is/has/can/should     |                           |
| React Components            | PascalCase                        | `ComponentName/index.tsx` |
| React Hooks                 | camelCase starting with `use`     | `useCustomHook.ts`        |
| React Providers             | PascalCase with `Provider` suffix | `ProviderName/index.tsx`  |
| Types and Interfaces        | PascalCase                        | `types.ts`                |


## Examples
### Constants, functions, enums

| Wrong ❌                                 | Right ✅                                                    |
|-----------------------------------------|------------------------------------------------------------|
| const UserName = 'John Doe';            | const userName = 'John Doe';                               |
| const max_retries = 3;                  | const maxRetries = 3;                                      |
| const authorized = true;                | const isAuthorized = true;                                 |
| export const maxLoginAttempts = 5;      | export const MAX_LOGIN_ATTEMPTS = 5;                       |
| export const CONFIG = { KEY: 'value' }; | export const CONFIG = { key: 'value' };                    |
| const load_menu = async () => { ... }   | const loadMenu = async () => { ... }                       |
| const permissionsCheck = () => boolean; | const hasPermissions = (permissionKey: string) => boolean; |
| const categoriesCheck = () => { ... }   | const isCategoryAvailable = (item, categories) => boolean; |
| enum userRoles = { ... }                | enum UserRoles = { ... }                                   |
| export enum ROLES = { ... }             | enum Roles = { ... }                                       |

### React Components

| Path -> Component Name     | Wrong ❌              | Right ✅              |
|----------------------------|----------------------|----------------------|
| `auth/ChangePassword`      | `authChangePassword` | `ChangePassword`     |
| `auth/ChangePassword/Form` | `PasswordChange`     | `ChangePasswordForm` |
| `auth/Login`               | `login`              | `Login`              |
| `Aside/Menu/Link`          | `Link`               | `AsideMenuLink`      |
| `Aside/Logo`               | `Logotype`           | `AsideLogo`          |
| `Aside/UserActions`        | `UserActions`        | `AsideUserActions`   |
| `TemporaryInnerPage`       | `TempPage` or `Page` | `TemporaryInnerPage` |



# 🤓 Nerd-Friendly

## General rules
* Always prefer descriptive and meaningful names over short or vague ones.
* Avoid abbreviations unless they are well-known acronyms.
* Use meaningful, descriptive names.
* Use the same vocabulary for the same type of variable.
* Prefix boolean value with `is`, `has`, `can`, `should`, etc.

## Rules by type
<details>
  <summary>Constants and Variables</summary>

* Use `camelCase` for variables and constants that are not exported or are local.
* Use `UPPER_SNAKE_CASE` for exported constants.
* Use `PascalCase` for enums.
* Avoid abbreviations unless widely understood.
* Use meaningful and pronounceable names to variables.

| Wrong ❌                                   | Right ✅                                   |
|-------------------------------------------|-------------------------------------------|
| let d; // elapsed time in days            | let elapsedTimeInDays;                    |
| const lnm = 'Hanks';                      | const lastName = 'Hanks';                 |
| const l = lstnm.length;                   | const lastNameLength = lastName.length;   |
| const boo = false;                        | const isComplete = false;                 |
| const theCustomersListWithoutFilter = []; | const allCustomers = [];                  |
| const songString = 'Remember the name';   | const songFileName = 'Remember the name'; |

* Use the same vocabulary for the same type of variable

| Wrong ❌             | Right ✅      |
|---------------------|--------------|
| getUserInfo();      | getUser();   |
| fetchClientData();  | fetchUser(); |
| loadBorrowerInfo(); | loadUser();  |

* Avoid Mental Mapping

**Wrong:**
```tsx
const locations = ["Austin","New York", "San Francisco"];
locations.forEach(l => {
  doStuff();
  doSomeOtherStuff();
  // ...
  // ...
  // ...
  // Wait, what is `l` for again?
  dispatch(l);
});
```

**Right:**
```tsx
const locations = ["Austin","New York", "San Francisco"];
locations.forEach(location => {
  doStuff();
  doSomeOtherStuff();
  // ...
  // ...
  // ...
  dispatch(location);
});
```

* Don't add unneeded context

**Wrong:**
```tsx
const Car = {
  carMake: "Honda",
  carModel: "Accord",
  carColor: "Blue",
};

const paintCar = (car, color) => {
  car.carColor = color;
}
```

**Right:**
```tsx
const Car = {
  make: "Honda",
  model: "Accord",
  color: "Blue"
};

const paintCar = (car, color) => {
  car.color = color;
}
```

</details>


<details>
  <summary>Functions</summary>

* Use **camelCase** for function names.
* Use verbs or verb phrases that clearly describe the action.
* Boolean-returning functions should be prefixed with `is`, `has`, `can`, `should`, etc.
* Avoid generic names like `handleClick` without context.


| Wrong ❌                  | Right ✅             |
|--------------------------|---------------------|
| toggler();               | toggle();           |
| nearest();               | getNearestNumber(); |
| handlerApplyInsurance(); | applyInsurance();   |
| birthday();              | isBirthDay();       |  
| permissionsCheck();      | hasPermissions();   |

</details>


<details>
  <summary>React Components</summary>

* Component names are in **PascalCase**.
* File/folder names match component names exactly.
* Main React component file: `index.tsx`
* SCSS module file: `index.module.scss`
* Types file: `types.ts`
* Component props types are named as `<ComponentName>Props`.
* Functional components typed with `FC` from React.


**Wrong:**
```tsx
const asideLogo = () => { ... }; // Component named in camelCase or lowercase:
export default asideLogo;

export type Props = { ... }; // no component name prefix
```

**Right:**
```tsx
// src/components/Aside/Logo/index.tsx
import type { FC } from 'react';
import type { AsideLogoProps } from 'components/Aside/Logo/types';

const AsideLogo: FC<AsideLogoProps> = ({ logo, logoPath, logoLink = '/' }) => {
  // component code
};

export default AsideLogo;

// src/components/Aside/Logo/types.ts
import type { FC, SVGProps } from 'react';

export type AsideLogoProps = {
  logo?: FC<SVGProps<SVGSVGElement>>;
  logoPath?: string;
  logoLink?: string;
};
```

### Because Someone Will Ask "Why":
Hunting down `Logo.tsx` inside a folder called `AsideLogoComponentFinal2` is a circle of hell Dante forgot to mention.

**One component = one folder = predictable imports.**
</details>


<details>
  <summary>React Custom Hooks</summary>
</details>

* Use **camelCase** starting with `use` prefix.
* Use descriptive names indicating the purpose.

**Wrong:**
```tsx
const fetchUserDataHook = () => { ... }; // no `use` prefix
const UseAuth = () => { ... }; // PascalCase
const useauth = () => { ... }; // lowercase after `use`
```

**Right:**
```tsx
const useAuth = () => { ... };
const useUserNavigation = () => { ... };
const useFetchUserData = () => { ... };
```