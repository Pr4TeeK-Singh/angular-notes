# Chapter 4 — Reactive Forms

[← Back to Index](../README.md)

---

## What is a Reactive Form?

A **Reactive Form** is a way to build and manage forms **using TypeScript code** rather than just HTML.

You define the form structure, fields, and validation rules **entirely in your component class** — giving you full control.

> **Analogy:** Think of a Template-driven form as filling out a paper form (HTML does the work). A Reactive form is like building that form yourself on a computer — you decide every field, every rule, every behavior.

### Why Reactive Forms?

| Feature | Template-Driven | Reactive |
|---------|----------------|----------|
| Form logic location | HTML | TypeScript class |
| Validation | HTML attributes | TypeScript code |
| Testing | Harder | Easier |
| Complex forms | Gets messy | Stays clean |
| Dynamic fields | Difficult | Easy |

---

## Key Building Blocks

### 1. `FormControl` — One Input Field

A `FormControl` represents **a single input field** and tracks its value and validation state.

```typescript
import { FormControl } from '@angular/forms';

// Create a FormControl with initial value
const nameControl = new FormControl('');         // empty field
const ageControl  = new FormControl(18);         // field with default value
```

```html
<!-- Connect it to an input in HTML -->
<input [formControl]="nameControl">
<p>Value: {{ nameControl.value }}</p>
<p>Valid: {{ nameControl.valid }}</p>
```

---

### 2. `FormGroup` — The Whole Form

A `FormGroup` is a **collection of FormControls** that represents your entire form.

```typescript
import { FormGroup, FormControl, Validators } from '@angular/forms';

export class RegistrationComponent {

  // Define the form with all its fields
  registrationForm = new FormGroup({
    name:     new FormControl(''),
    email:    new FormControl(''),
    password: new FormControl('')
  });

  onSubmit() {
    console.log(this.registrationForm.value);
    // { name: "John", email: "john@gmail.com", password: "123456" }
  }
}
```

```html
<!-- Connect the FormGroup to your HTML form -->
<form [formGroup]="registrationForm" (ngSubmit)="onSubmit()">

  <input formControlName="name"     placeholder="Your name">
  <input formControlName="email"    placeholder="Your email">
  <input formControlName="password" placeholder="Password" type="password">

  <button type="submit">Register</button>
</form>
```

---

### 3. `FormBuilder` — Shortcut

`FormBuilder` is a helper service that lets you write the same form with **less code**.

```typescript
import { FormBuilder, Validators } from '@angular/forms';

export class RegistrationComponent {

  registrationForm;   // will hold the form

  constructor(private fb: FormBuilder) {
    // FormBuilder shortcut — much cleaner
    this.registrationForm = this.fb.group({
      name:     [''],               // ['initial value', validators]
      email:    [''],
      password: ['']
    });
  }
}
```

> `FormBuilder.group()` does the exact same thing as `new FormGroup({...})` — it's just shorter to write.

---

## Validation

Validators are **rules** that a field must pass before the form is considered valid.

### Built-in Validators

| Validator | What it checks |
|-----------|---------------|
| `Validators.required` | Field must not be empty |
| `Validators.minLength(n)` | Minimum n characters |
| `Validators.maxLength(n)` | Maximum n characters |
| `Validators.email` | Must be a valid email format |
| `Validators.min(n)` | Minimum numeric value |
| `Validators.max(n)` | Maximum numeric value |
| `Validators.pattern(regex)` | Must match the pattern |

```typescript
this.registrationForm = this.fb.group({
  name: ['', [
    Validators.required,           // can't be empty
    Validators.minLength(3)        // at least 3 characters
  ]],
  email: ['', [
    Validators.required,
    Validators.email               // must look like an email
  ]],
  password: ['', [
    Validators.required,
    Validators.minLength(8)        // password must be 8+ chars
  ]]
});
```

### Showing Validation Errors in HTML

```html
<form [formGroup]="registrationForm" (ngSubmit)="onSubmit()">

  <!-- Name field with error message -->
  <div>
    <input formControlName="name" placeholder="Your name">

    <!-- Show error only if field was touched AND invalid -->
    <div *ngIf="registrationForm.get('name')?.touched &&
                registrationForm.get('name')?.invalid">

      <small *ngIf="registrationForm.get('name')?.errors?.['required']">
        Name is required.
      </small>
      <small *ngIf="registrationForm.get('name')?.errors?.['minlength']">
        Name must be at least 3 characters.
      </small>
    </div>
  </div>

  <!-- Email field -->
  <div>
    <input formControlName="email" placeholder="Email">
    <small *ngIf="registrationForm.get('email')?.touched &&
                  registrationForm.get('email')?.errors?.['email']">
      Please enter a valid email.
    </small>
  </div>

  <!-- Disable button if form is invalid -->
  <button type="submit" [disabled]="registrationForm.invalid">
    Register
  </button>

</form>
```

---

## Useful Form Properties

```typescript
this.registrationForm.value          // current values of all fields
this.registrationForm.valid          // true if all fields pass validation
this.registrationForm.invalid        // true if any field fails validation
this.registrationForm.touched        // true if user has clicked any field
this.registrationForm.dirty          // true if user has changed any value

this.registrationForm.get('name').value    // value of a specific field
this.registrationForm.get('name').errors   // errors of a specific field
```

---

## Complete Example

```typescript
import { Component } from '@angular/core';
import { FormBuilder, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html'
})
export class LoginComponent {

  loginForm;
  loginMessage = '';

  constructor(private fb: FormBuilder) {
    this.loginForm = this.fb.group({
      email:    ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(6)]]
    });
  }

  onSubmit() {
    if (this.loginForm.valid) {
      console.log('Logging in with:', this.loginForm.value);
      this.loginMessage = 'Login successful!';
    } else {
      this.loginMessage = 'Please fix the errors above.';
    }
  }
}
```

```html
<form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
  <input formControlName="email"    type="email"    placeholder="Email">
  <input formControlName="password" type="password" placeholder="Password">
  <button type="submit" [disabled]="loginForm.invalid">Login</button>
  <p>{{ loginMessage }}</p>
</form>
```

---

## Summary

| Building Block | What it is |
|----------------|-----------|
| `FormControl` | One input field — tracks value + validity |
| `FormGroup` | The whole form — collection of FormControls |
| `FormBuilder` | Shortcut service to write forms with less code |
| `Validators` | Built-in rules (required, email, minLength, etc.) |

---

[← Previous Chapter](chapter-3-routing.md) | [Back to Index](../README.md) | [Next Chapter →](chapter-5-http-client.md)
