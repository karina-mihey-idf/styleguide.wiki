# ☝ tl;dr

## General rules
* Always prefer descriptive and meaningful names over short or vague ones.
* Avoid abbreviations unless they are well-known acronyms.
* Exported constants use `UPPER_SNAKE_CASE`; local constants use `camelCase`.
* Prefix boolean variables and functions with `is`, `has`, `can`, `should`, etc.
* Use verbs or verb phrases that clearly describe the action in functions name.
* Avoid generic names like `handleClick` without context.

### React
* For React components and providers, always use folder + `index.tsx` pattern for better import paths and scalability.
* Custom hooks and functions files should be camelCase starting with lowercase letter.
* Component names are PascalCase.
* Component names reflect their folder structure and purpose and use concatenated folder names as prefixes.
