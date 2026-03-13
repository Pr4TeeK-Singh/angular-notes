# 🅰️ Angular — Complete Study Notes

> A structured, beginner-friendly guide to Angular covering Components, Services, Routing, Forms, HTTP, and more — written in plain English with code examples.

---

## 📖 Table of Contents

| # | Chapter | Topics Covered |
|---|---------|----------------|
| 1 | [Components](chapters/chapter-1-components.md) | What is a Component, Decorator, Template, Class, Styles, Data Binding |
| 2 | [Services & Dependency Injection](chapters/chapter-2-services-and-di.md) | What is a Service, Why Use Services, DI, @Injectable |
| 3 | [Routing](chapters/chapter-3-routing.md) | SPA Navigation, RouterModule, router-outlet, Route Params, Guards, Lazy Loading |
| 4 | [Reactive Forms](chapters/chapter-4-reactive-forms.md) | FormControl, FormGroup, FormBuilder, Validation |
| 5 | [HTTP Client & Observables](chapters/chapter-5-http-client.md) | HttpClientModule, GET/POST/PUT/DELETE, RxJS Observables |
| 6 | [Modules](chapters/chapter-6-modules.md) | NgModules, Root Module, Feature Modules, Lazy Loading |

---

## 📚 Chapter Summaries

### [Chapter 1 — Components](chapters/chapter-1-components.md)
The building blocks of every Angular app. Covers the **@Component decorator**, **HTML template**, **TypeScript class**, and **CSS styles**. Explains all 4 types of data binding — interpolation, property binding, event binding, and two-way binding.

### [Chapter 2 — Services & Dependency Injection](chapters/chapter-2-services-and-di.md)
Explains why logic should live in **Services** rather than components. Covers the **@Injectable decorator**, `providedIn: 'root'`, and how Angular's **Dependency Injection** system automatically creates and shares service instances across the app.

### [Chapter 3 — Routing](chapters/chapter-3-routing.md)
Covers how Angular navigates between pages **without reloading the browser** (SPA). Explains `RouterModule`, `<router-outlet>`, `routerLink`, **route parameters**, **programmatic navigation**, **Route Guards**, and **Lazy Loading**.

### [Chapter 4 — Reactive Forms](chapters/chapter-4-reactive-forms.md)
Covers building forms using **TypeScript code** instead of just HTML. Explains `FormControl`, `FormGroup`, `FormBuilder`, and how to add **validators** for user input.

### [Chapter 5 — HTTP Client & Observables](chapters/chapter-5-http-client.md)
Covers how Angular talks to a backend server using `HttpClientModule`. Explains **GET, POST, PUT, DELETE** requests and how to handle asynchronous responses using **RxJS Observables** and `subscribe()`.

### [Chapter 6 — Modules](chapters/chapter-6-modules.md)
Covers how Angular organizes code into **NgModules**. Explains the **Root Module**, **Feature Modules**, and how **Lazy Loading** speeds up your app by loading code only when needed.

---

## 🗂️ How to Use These Notes

- Each chapter file is self-contained and can be read independently.
- Code examples are included for every key concept.
- Notes are written in plain English — ideal for beginners and revision.

---

## 🛠️ Prerequisites

- Basic knowledge of HTML, CSS, and JavaScript/TypeScript.
- Node.js and Angular CLI installed (`npm install -g @angular/cli`).
- Create a new project with `ng new my-app`.

---

## 📌 Quick Reference

| Concept | Chapter |
|---------|---------|
| @Component decorator | [Ch. 1](chapters/chapter-1-components.md#1-component-decorator) |
| Data Binding (all 4 types) | [Ch. 1](chapters/chapter-1-components.md#2-template-html--data-binding) |
| Why use Services | [Ch. 2](chapters/chapter-2-services-and-di.md#why-do-services-exist) |
| Dependency Injection | [Ch. 2](chapters/chapter-2-services-and-di.md#what-is-dependency-injection-di) |
| SPA & router-outlet | [Ch. 3](chapters/chapter-3-routing.md#key-concepts) |
| Route Guards | [Ch. 3](chapters/chapter-3-routing.md#route-guards) |
| Lazy Loading | [Ch. 3](chapters/chapter-3-routing.md#lazy-loading) |
| FormBuilder | [Ch. 4](chapters/chapter-4-reactive-forms.md#3-formbuilder--shortcut) |
| HTTP GET / POST | [Ch. 5](chapters/chapter-5-http-client.md#common-http-requests) |
| Observables & subscribe | [Ch. 5](chapters/chapter-5-http-client.md#rxjs-observables) |

---

*Notes compiled for learning purposes. Angular is a trademark of Google LLC.*
