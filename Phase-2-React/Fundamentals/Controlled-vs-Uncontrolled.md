# Controlled vs Uncontrolled Components

One of the most fundamental patterns in React: **who owns the form state — React or the DOM?**

---

## Controlled Components

A controlled component is one where **React state is the single source of truth** for the input's value. The component controls the input by:

1. Storing the value in state.
2. Passing the value to the input.
3. Updating the state on every change via an event handler.

```jsx
import { useState } from 'react';

function ControlledInput() {
  const [value, setValue] = useState('');

  const handleChange = (e) => {
    setValue(e.target.value);
  };

  return (
    <div>
      <input type="text" value={value} onChange={handleChange} />
      <p>You typed: {value}</p>
    </div>
  );
}
```

### How It Works

```
User types "A"
  → onChange fires
    → setValue('A')
      → Re-render
        → input value="A" (controlled by React)
```

### Controlled Form Example

```jsx
function SignupForm() {
  const [form, setForm] = useState({
    email: '',
    password: '',
    role: 'user',
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Submitting:', form);
    // Validate, transform, submit — you have full access to the data
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        type="email"
        value={form.email}
        onChange={handleChange}
        placeholder="Email"
      />
      <input
        name="password"
        type="password"
        value={form.password}
        onChange={handleChange}
        placeholder="Password"
      />
      <select name="role" value={form.role} onChange={handleChange}>
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>
      <button type="submit">Sign Up</button>
    </form>
  );
}
```

### Benefits of Controlled Components

- **Instant validation** — validate on every keystroke.
- **Conditional disabling** — disable submit until form is valid.
- **Input formatting** — enforce formats (phone numbers, credit cards).
- **Single source of truth** — state is always in sync.

```jsx
// Example: enforcing uppercase input
function UppercaseInput() {
  const [value, setValue] = useState('');

  return (
    <input
      value={value}
      onChange={(e) => setValue(e.target.value.toUpperCase())}
    />
  );
}
```

---

## Uncontrolled Components

An uncontrolled component lets the **DOM manage its own state**. You read the value when you need it using a **ref**.

```jsx
import { useRef } from 'react';

function UncontrolledInput() {
  const inputRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Input value:', inputRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" ref={inputRef} defaultValue="initial" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

> [!info] Note the use of `defaultValue` instead of `value`. Using `value` without `onChange` makes the input read-only.

### How It Works

```
User types "A"
  → DOM updates the input internally (no React re-render)
  → On submit, read inputRef.current.value
```

### Uncontrolled Form Example

```jsx
function UncontrolledForm() {
  const formRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    const formData = new FormData(formRef.current);
    const data = Object.fromEntries(formData);
    console.log(data); // { email: '...', password: '...', role: '...' }
  };

  return (
    <form ref={formRef} onSubmit={handleSubmit}>
      <input name="email" type="email" defaultValue="" placeholder="Email" />
      <input name="password" type="password" defaultValue="" placeholder="Password" />
      <select name="role" defaultValue="user">
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>
      <button type="submit">Sign Up</button>
    </form>
  );
}
```

---

## File Inputs — Always Uncontrolled

File inputs (`<input type="file">`) are **always uncontrolled** because their value is read-only for security reasons. You cannot set the value of a file input programmatically.

```jsx
function FileUpload() {
  const fileRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    const file = fileRef.current.files[0];
    console.log('Selected file:', file.name, file.size);
    // Upload the file...
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="file" ref={fileRef} accept="image/*" />
      <button type="submit">Upload</button>
    </form>
  );
}
```

---

## When to Use Each

| Criteria                        | Controlled | Uncontrolled |
| ------------------------------- | ---------- | ------------ |
| Real-time validation            | ✅          | ❌            |
| Instant field formatting        | ✅          | ❌            |
| Conditional submit button       | ✅          | ❌            |
| Dynamic inputs (add/remove)     | ✅          | ❌            |
| Simple form, fewer re-renders   | ❌          | ✅            |
| File inputs                     | ❌          | ✅ (only)     |
| Integrating with non-React code | ❌          | ✅            |
| Performance-critical large forms| ❌          | ✅            |

> [!tip] **Default to controlled components** when building React apps. Only reach for uncontrolled when you have a specific reason (performance, file inputs, non-React integration).

---

## Form Libraries and Their Approach

### React Hook Form (Uncontrolled)

React Hook Form uses **uncontrolled components** with refs under the hood. This means fewer re-renders and better performance for large forms.

```jsx
import { useForm } from 'react-hook-form';

function RHFForm() {
  const { register, handleSubmit, formState: { errors } } = useForm();

  const onSubmit = (data) => console.log(data);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email', { required: 'Email is required' })} />
      {errors.email && <span>{errors.email.message}</span>}

      <input
        type="password"
        {...register('password', { minLength: { value: 8, message: 'Min 8 chars' } })}
      />
      {errors.password && <span>{errors.password.message}</span>}

      <button type="submit">Submit</button>
    </form>
  );
}
```

### Formik (Controlled)

Formik uses **controlled components** — it manages state and passes value/onChange to every field.

```jsx
import { Formik, Form, Field, ErrorMessage } from 'formik';
import * as Yup from 'yup';

const schema = Yup.object({
  email: Yup.string().email('Invalid email').required('Required'),
  password: Yup.string().min(8, 'Min 8 chars').required('Required'),
});

function FormikForm() {
  return (
    <Formik
      initialValues={{ email: '', password: '' }}
      validationSchema={schema}
      onSubmit={(values) => console.log(values)}
    >
      <Form>
        <Field name="email" type="email" />
        <ErrorMessage name="email" component="span" />

        <Field name="password" type="password" />
        <ErrorMessage name="password" component="span" />

        <button type="submit">Submit</button>
      </Form>
    </Formik>
  );
}
```

### Comparison

| Feature                | React Hook Form         | Formik                |
| ---------------------- | ----------------------- | --------------------- |
| Approach               | Uncontrolled (refs)     | Controlled (state)    |
| Re-renders             | Minimal                 | On every change       |
| Bundle size            | ~9 KB                   | ~44 KB (+ Yup)        |
| Performance            | Better for large forms  | Can be slower         |
| Learning curve         | Moderate                | Moderate              |
| Built-in validation    | Yes (register options)  | Via Yup/custom        |

---

## Mixed Pattern: Switching Between Controlled and Uncontrolled

> [!warning] A component should be **either** controlled or uncontrolled — not switch between the two during its lifetime.

```jsx
// ❌ BAD: switching from uncontrolled to controlled
function BadInput() {
  const [value, setValue] = useState(undefined); // starts uncontrolled

  return (
    <input
      value={value}              // undefined → uncontrolled
      onChange={(e) => setValue(e.target.value)} // now defined → controlled!
    />
  );
  // React will warn: "A component is changing an uncontrolled input to be controlled"
}

// ✅ GOOD: start with a defined value
function GoodInput() {
  const [value, setValue] = useState(''); // starts controlled (empty string)

  return (
    <input
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  );
}
```

---

## Key Takeaways

- **Controlled**: React state owns the value → `value` + `onChange`.
- **Uncontrolled**: DOM owns the value → `defaultValue` + `ref`.
- Use controlled when you need real-time validation, formatting, or conditional logic.
- Use uncontrolled for simple forms, file inputs, or performance-critical scenarios.
- **Never switch** an input between controlled and uncontrolled.
- React Hook Form = uncontrolled (fast), Formik = controlled (re-renders more).
- File inputs are **always** uncontrolled.
