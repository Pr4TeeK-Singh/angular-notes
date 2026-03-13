# Chapter 1 — Components

[← Back to Index](../README.md)

---

## What is a Component?

A **component** is a small, reusable piece of the UI that controls a specific part of the screen.

Think of a webpage as a collection of Lego blocks. Each block is a component — it does its own thing, has its own look, and can be reused wherever needed.

> **Analogy:** A YouTube page has a video player component, a comments component, a recommended videos component, and a header component — all separate, all working independently.

### A component has 3 parts:

| Part | File | What it does |
|------|------|-------------|
| **TypeScript Class** | `.ts` | Logic and data |
| **HTML Template** | `.html` | What the user sees |
| **CSS Styles** | `.css` | How it looks |

Instead of writing one giant HTML file with everything mixed together, Angular lets you split the app into **small, manageable, independent pieces**.

---

## Basic Component Example

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-example',                        // the custom HTML tag
  templateUrl: './example.component.html',        // the HTML file
  styleUrls: ['./example.component.css']          // the CSS file
})
export class ExampleComponent {
  title = "Hello Angular";                        // data
}
```

You use this component in any HTML like this:
```html
<app-example></app-example>
```

Angular replaces that tag with the component's HTML automatically.

---

## 1. `@Component` Decorator

The `@Component` decorator is placed above the class to tell Angular:
**"This class is a component — treat it specially."**

It contains **metadata** (configuration info) about the component.

| Property | What it means |
|----------|--------------|
| `selector` | The custom HTML tag name (e.g. `<app-header>`) |
| `templateUrl` | Path to the HTML file |
| `template` | Inline HTML (alternative to `templateUrl`) |
| `styleUrls` | Array of paths to CSS files |
| `styles` | Inline CSS (alternative to `styleUrls`) |

```typescript
@Component({
  selector: 'app-header',
  template: `<h1>Welcome!</h1>`,    // inline HTML — no separate file needed
  styles: [`h1 { color: blue; }`]   // inline CSS
})
export class HeaderComponent { }
```

---

## 2. Template (HTML) & Data Binding

The **template** defines what the user sees. Angular templates are more powerful than regular HTML because they support **data binding** — connecting the HTML to the TypeScript class.

There are **4 types of data binding**:

---

### Type 1 — Interpolation `{{ }}`
Display data **from class → HTML**.

```typescript
export class ExampleComponent {
  name = "John";
  age = 25;
}
```
```html
<p>Name: {{ name }}</p>     <!-- shows: Name: John -->
<p>Age: {{ age }}</p>       <!-- shows: Age: 25 -->
```

---

### Type 2 — Property Binding `[ ]`
Set an HTML element's **property** from the class.

```typescript
export class ExampleComponent {
  imageUrl = "https://example.com/photo.jpg";
  isDisabled = true;
}
```
```html
<img [src]="imageUrl">                  <!-- binds src property -->
<button [disabled]="isDisabled">Click</button>   <!-- disables the button -->
```

---

### Type 3 — Event Binding `( )`
React to **user actions** (clicks, typing, etc.) and call a method.

```typescript
export class ExampleComponent {
  count = 0;

  increment() {
    this.count++;
  }
}
```
```html
<button (click)="increment()">Click Me</button>
<p>Count: {{ count }}</p>
```

---

### Type 4 — Two-Way Binding `[( )]`
Data flows **both ways** — from class to HTML AND from HTML to class at the same time. Used for form inputs.

```typescript
export class ExampleComponent {
  username = "";
}
```
```html
<input [(ngModel)]="username" placeholder="Enter name">
<p>Hello, {{ username }}!</p>    <!-- updates live as you type -->
```

> As the user types in the input, `username` updates instantly — and the paragraph updates immediately too.

---

### Summary of Data Binding

| Type | Syntax | Direction | Use case |
|------|--------|-----------|---------|
| Interpolation | `{{ value }}` | Class → HTML | Display data |
| Property Binding | `[property]="value"` | Class → HTML | Set element properties |
| Event Binding | `(event)="method()"` | HTML → Class | Handle user actions |
| Two-Way Binding | `[(ngModel)]="value"` | Both ways | Form inputs |

---

## 3. Component Class (Logic)

The **TypeScript class** is where all the logic lives — variables, methods, calculations.

```typescript
export class ProductComponent {
  productName = "Laptop";
  price = 999;
  inStock = true;

  applyDiscount() {
    this.price = this.price * 0.9;    // 10% discount
  }
}
```
```html
<h2>{{ productName }}</h2>
<p>Price: ${{ price }}</p>
<p>In Stock: {{ inStock }}</p>
<button (click)="applyDiscount()">Apply 10% Discount</button>
```

When `applyDiscount()` is called, Angular **automatically detects the change** and updates the HTML — this is called **Change Detection**.

---

## 4. Component Styles

Each component has its **own CSS** that is completely **isolated** — styles in one component don't accidentally affect other components.

```css
/* example.component.css */
h2 {
  color: blue;
  font-size: 24px;
}

button {
  background-color: green;
  color: white;
  padding: 10px 20px;
}
```

> This `h2` style only affects THIS component's `h2` — not any other component's `h2`. This isolation prevents style conflicts.

---

## 5. Common Directives in Templates

Directives are special instructions you add to HTML elements.

### `*ngIf` — Show or hide an element

```html
<p *ngIf="isLoggedIn">Welcome back!</p>
<p *ngIf="!isLoggedIn">Please log in.</p>
```

### `*ngFor` — Repeat an element for each item in a list

```typescript
students = ["Alice", "Bob", "Charlie"];
```
```html
<ul>
  <li *ngFor="let student of students">{{ student }}</li>
</ul>
<!-- renders: Alice, Bob, Charlie as list items -->
```

### `[ngClass]` — Add CSS classes conditionally

```html
<p [ngClass]="{'highlight': isImportant, 'error': hasError}">
  Status message
</p>
```

---

## Component Lifecycle Hooks

Angular calls specific methods at different stages of a component's life.

| Hook | When it runs |
|------|-------------|
| `ngOnInit()` | After component is created — fetch data here |
| `ngOnChanges()` | When input properties change |
| `ngOnDestroy()` | Before component is destroyed — clean up here |

```typescript
export class ExampleComponent implements OnInit, OnDestroy {

  ngOnInit() {
    console.log("Component created — fetching data...");
    // great place to call a service and load data
  }

  ngOnDestroy() {
    console.log("Component destroyed — cleaning up...");
    // cancel subscriptions, clear timers here
  }
}
```

---

[← Back to Index](../README.md) | [Next Chapter →](chapter-2-services-and-di.md)
