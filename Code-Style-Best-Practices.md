# ☝ tl;dr

* Keep import statements grouped and ordered: external libraries first, then internal modules.
* Always **wrap conditions in round brackets `()`**, including ternary expressions and calculated values.
* Use early returns to reduce nesting.
* Always use braces `{}` for **all** `if`, `else if`, and `else` blocks, even if the block contains only one statement.
* Always run configured linters `ESLint` and `styleLint`.
* Keep code simple, readable, and maintainable.

# 🤓 Nerd-Friendly
<details>
  <summary>Imports</summary>

* Group imports by:
*   React and core libraries
*   External libraries
*   Internal modules (components, hooks, utils)
* Use absolute imports where configured (e.g., `components/MyComponent`).
* Sort imports alphabetically within groups.
</details>

<details>
  <summary>Conditions</summary>

## Prefer `if/return` pattern instead of `if/else`
* Prefer **early return** pattern to reduce nesting and improve readability.
* Avoid unnecessary `else` blocks after a return statement.
* Always use **curly braces `{}`** for all `if`, `else if`, and `else` blocks, even if the block contains a single statement.

**Wrong:**

```tsx
function getStatusMessage(status: string) {
  if (status === 'error') {
    return 'Error occurred';
  } else {
    return 'All good';
  }
}

if (!user) return null;

if (value > 5)
  doSomething();
else
  doOtherThing();
```

**Right:**

```tsx
function getStatusMessage(status: string) {
  if (status === 'error') {
    return 'Error occurred';
  }

  return 'All good';
}

if (!user) {
  return null;
}

if (value > 5) {
  doSomething();
  return;
}

doOtherThing();
```

---

## Use Parentheses `()` for Calculated Values and Expressions
* Wrap all calculated expressions or complex conditions in parentheses for clarity.
* Wrap ternary expressions in parentheses in JSX and variable assignments.

**Wrong:**
```tsx
if (value > 5 && isActive || count < 10) {
  doSomething();
}

const message = isLoggedIn ? 'Welcome' : 'Please log in';

{isLoading ? <Loader /> : <Component />}

const value = a || b;
```

**Right:**
```tsx
if (((value > 5) && isActive) || (count < 10)) {
  doSomething();
}

const message = (isLoggedIn ? 'Welcome' : 'Please log in');

{(isLoading ? <Loader /> : <Component />)}

const value = (a || b);
```

### Because Someone Will Ask "Why"
<img width="490" height="367" alt="image" src="https://github.com/user-attachments/assets/941b5eda-fa21-49ab-ba4a-0e7bf6d2d7eb" />

```tsx
// what do you think author meant here?
const id = parseInt(localityId) === $scope.settlementId || $scope.regionId;
```

</details>