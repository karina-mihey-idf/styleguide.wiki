**legoland-frontend** internally uses **Formik** and **Yup** for form state management and validation.

# Helpful Notes

* `FormControl` automatically connects to Formik context provided by `Form`.
* Validation uses `Yup` schemas from `legoland`.
* Form submission handlers receive `Formik` helpers for error handling.

## Related articles
1. [API integration](https://github.com/karina-mihey-idf/styleguide/wiki/API-Integration)

---


# Adding a New Form with Legoland

## Summary

* Define form types and validation schema using legoland's Yup wrapper.
* Create form UI with `FormControl` components.
* Use legoland's `Form` component to handle form state and submission.
* Use `ToastsHelpers` for user feedback.
* Use SCSS modules for styling if needed.

---

## Step 1: Define Form Types

Create a new folder for your form, e.g., `components/{YourFeature}/Form/`.
Inside, create a `types.ts` file to define the form values and props.

**Example**:
```ts
// components/{YourFeature}/Form/types.ts
// types
import type { FormProviderProps } from 'legoland-frontend';

export type YourFormValues = {
  field1: string;
  field2: number;
  // add other fields
};

// if NO additional props for Form component are needed
export type YourFormProps = FormProviderProps<YourFormValues>;

OR

// if additional props for Form component are needed
export type YourFormProps = {
  // additional props declaration
} & FormProviderProps<YourFormValues>;
```

---

## Step 2: Define Form Config

Create a `config.ts` file to define:
* Initial form values
* Validation schema using `Yup`
* Form fields configuration (labels, names, etc.)

```ts
// components/{YourFeature}/Form/config.ts
// libraries
import { Yup, YUP_VALIDATIONS } from 'legoland-frontend';
// types
import type { YourFormValues } from 'components/{YourFeature}/Form/types';

export const VALIDATION_SCHEMA = Yup.object({
  field1: YUP_VALIDATIONS.requiredString,
  field2: YUP_VALIDATIONS.requiredNumber,
  // add other validations
});

export const INITIAL_VALUES: YourFormValues = {
  field1: '',
  field2: 0,
  // initial values for other fields
};

export const FORM_FIELDS_CONFIG = [
  {
    name: 'field1',
    label: 'Field 1:',
    // other FormControl accepted props
  },
  {
    name: 'field2',
    label: 'Field 2:',
    // other FormControl accepted props
  },
  // other fields
];
```

---

## Step 3: Create Form UI Component

Create `index.tsx` inside `Form` folder to render form fields using `FormControl` from legoland.

```tsx
// components/yourFeature/Form/index.tsx
// libraries
import { FormControl, FormControlsTypes } from 'legoland-frontend';
// constants
import { FORM_FIELDS_CONFIG } from 'components/{YourFeature}/Form/config';
// types
import type { YourFormProps } from 'components/{YourFeature}/Form/types';
import type { FC } from 'react';

const YourForm: FC<YourFormProps> = ({ formProviderProps }) => (
  <>
    {FORM_FIELDS_CONFIG.map((field) => (
      <FormControl
        key={field.name}
        fieldType={FormControlsTypes.checkbox} // FormControlsTypes.input will be used by default
        formProviderProps={formProviderProps}
        label={field.label}
        name={field.name}
      />
    ))}

    <button
      className="button button-primary"
      disabled={formProviderProps.isSubmitting}
      type="submit"
    >
      Save
    </button>
  </>
);

export default YourForm;
```

---

## Step 4: Create Form Container Component

Create a container component to handle form submission and business logic.

```tsx
// components/yourFeature/types.tx
// types
import type { YourFormValues } from 'components/{YourFeature}/Form/types';
import type { FormikHelpers } from 'legoland-frontend';

export type YourFormSubmit = (values: YourFormValues, helpers: FormikHelpers<YourFormValues>) => Promise<void>;

// components/yourFeature/index.tsx
// libraries
import { Form, ToastsHelpers } from 'legoland-frontend';
// components
import YourForm from 'components/{YourFeature}/Form';
// constnats
import { INITIAL_VALUES, VALIDATION_SCHEMA } from 'components/{YourFeature}/Form/config';
// types
import type { YourFormSubmit } from 'components/{YourFeature}/types;
import type { YourFormValues } from 'components/{YourFeature}/Form/types';
import type { FC } from 'react';

const YourFeature: FC<{ closeCallback?: () => void }> = ({ closeCallback }) => {
  const handleSubmit: YourFormSubmit = async (values, { setErrors }) => {
    try {
      // Your submit logic here, e.g. API call
      // await apiCall(values);

      ToastsHelpers.addSuccessToast('Operation successful');
    } catch (e) {
      ToastsHelpers.addErrorToast('Error during operation');
    }
  };

  return (
    <Form
      extraParams={{ ... }} // any additional props for YourForm component
      formFieldsComponent={YourForm}
      formName="your-form-name"
      initialValues={INITIAL_VALUES}
      submit={handleSubmit}
      validationSchema={VALIDATION_SCHEMA}
    />
  );
};

export default YourFeature;
```

---