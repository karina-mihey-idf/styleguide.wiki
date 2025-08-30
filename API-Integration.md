## General rules
* Create a centralized `axios` instance with base config.
* Use `async/await` for API calls.
* Handle errors with `try/catch` and user feedback (e.g., toasts).
* Keep API calls outside components or in hooks.
* Never trust data you don't create.


**Wrong:**
```tsx
api.get('/data').then(response => {
  return response.data;
}).catch(error => {
  console.log(error);
});

const person = await fetch(apiRoute);
person.name.first // TypeError: Cannot read property 'first' of undefined
person.name.last // TypeError: Cannot read property 'last' of undefined
```

**Right:**
```tsx
// api.ts
export const callApi = () => axois.get(apiRoute);

// Component/index.tsx
// api
import { callApi } from 'api';

try {
  const person = await callApi();

  person && person.name && person.name.first
  person?.name?.first
} catch (e) {
  addErrorToast();
}
```