# ☝ tl;dr


# 🤓 Nerd-Friendly


<details>
  <summary>Conditions</summary>

## Conditions and Control Flow
* Always use **curly braces `{}`** for all `if`, `else if`, and `else` blocks, even if the block contains a single statement.
* Prefer **early return** pattern to reduce nesting and improve readability.

**Wrong:**

```tsx
if (!user) return null;

if (value > 5)
  doSomething();
else
  doOtherThing();
```

**Right:**

```tsx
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

</details>