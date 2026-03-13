# Chapter 6 — Modules

[← Back to Index](../README.md)

---

## What is a Module?

A **Module** in Angular is a **container that groups related things together** — components, services, directives, and pipes that belong to the same feature.

Think of modules as **folders for your app's features**. Instead of having everything in one place, you organize code into logical groups.

> **Analogy:** A module is like a **department in a company**. The HR department has its own staff, tools, and processes. The Finance department has its own. Each department is self-contained but works as part of the whole company.

---

## Every App Has a Root Module

Every Angular app has at least one module — the **Root Module** (usually called `AppModule`).

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { HomeComponent } from './home/home.component';
import { HeaderComponent } from './header/header.component';

@NgModule({
  declarations: [
    AppComponent,       // components, directives, pipes that belong here
    HomeComponent,
    HeaderComponent
  ],
  imports: [
    BrowserModule,      // other modules this module needs
    AppRoutingModule
  ],
  providers: [],        // services (usually empty — use @Injectable instead)
  bootstrap: [AppComponent]   // the root component to start with
})
export class AppModule { }
```

### The `@NgModule` Decorator

| Property | What goes here |
|----------|---------------|
| `declarations` | Components, directives, and pipes that **belong to this module** |
| `imports` | Other modules this module **needs** |
| `providers` | Services (usually handled by `@Injectable` instead) |
| `exports` | Things this module **shares with other modules** |
| `bootstrap` | The root component (only in the root module) |

---

## Why Split Into Multiple Modules?

As your app grows, putting everything in `AppModule` becomes messy.

### One Module (messy)
```
AppModule
├── HomeComponent
├── AboutComponent
├── LoginComponent
├── AdminDashboardComponent
├── AdminUsersComponent
├── AdminReportsComponent
├── AdminSettingsComponent
└── ... 50 more components
```

### Multiple Modules (organized)
```
AppModule (root)
├── HomeComponent
├── AboutComponent
├── LoginComponent
│
├── AdminModule (feature module)
│   ├── AdminDashboardComponent
│   ├── AdminUsersComponent
│   ├── AdminReportsComponent
│   └── AdminSettingsComponent
│
└── UserModule (feature module)
    ├── ProfileComponent
    └── SettingsComponent
```

---

## Feature Modules

A **Feature Module** groups everything related to one feature of the app.

```typescript
// admin/admin.module.ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { AdminDashboardComponent } from './dashboard/admin-dashboard.component';
import { AdminUsersComponent } from './users/admin-users.component';

@NgModule({
  declarations: [
    AdminDashboardComponent,
    AdminUsersComponent
  ],
  imports: [
    CommonModule      // CommonModule (not BrowserModule) for feature modules
  ]
})
export class AdminModule { }
```

---

## Lazy Loading

By default, all modules are loaded when the app starts — even ones the user might never visit. This slows down startup.

**Lazy Loading** = load a module **only when the user navigates to that route**.

### Without Lazy Loading
```
App starts → loads ALL modules → slower startup
User visits /admin → already loaded (but wasted time loading at start)
```

### With Lazy Loading
```
App starts → loads only root module → FAST startup
User visits /admin → loads AdminModule NOW → just-in-time loading
```

### Setting Up Lazy Loading

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '', component: HomeComponent },       // loaded immediately

  {
    path: 'admin',
    loadChildren: () =>
      import('./admin/admin.module').then(m => m.AdminModule)
      // AdminModule only loads when user visits /admin
  },

  {
    path: 'user',
    loadChildren: () =>
      import('./user/user.module').then(m => m.UserModule)
      // UserModule only loads when user visits /user
  }
];
```

The Admin module needs its own routing:

```typescript
// admin/admin-routing.module.ts
const routes: Routes = [
  { path: '',         component: AdminDashboardComponent },   // /admin
  { path: 'users',    component: AdminUsersComponent },       // /admin/users
  { path: 'reports',  component: AdminReportsComponent }      // /admin/reports
];

@NgModule({
  imports: [RouterModule.forChild(routes)],    // forChild (not forRoot)
  exports: [RouterModule]
})
export class AdminRoutingModule { }
```

---

## Shared Modules

If multiple feature modules need the same components (e.g., a loading spinner, a card component), put them in a **Shared Module** and import it wherever needed.

```typescript
// shared/shared.module.ts
@NgModule({
  declarations: [
    LoadingSpinnerComponent,
    CardComponent,
    ButtonComponent
  ],
  imports: [CommonModule],
  exports: [                          // export so other modules can use them
    LoadingSpinnerComponent,
    CardComponent,
    ButtonComponent,
    CommonModule                      // re-export for convenience
  ]
})
export class SharedModule { }
```

```typescript
// admin.module.ts
@NgModule({
  imports: [
    SharedModule    // now AdminModule can use LoadingSpinner, Card, Button
  ]
})
export class AdminModule { }
```

---

## Benefits of Lazy Loading

| Benefit | What it means |
|---------|--------------|
| **Faster initial load** | App starts with a smaller bundle |
| **Better performance** | Users only download code they actually use |
| **Scalability** | Large apps stay fast as you add more features |
| **Code splitting** | Each lazy module becomes its own separate file |

---

## Summary

| Concept | What it is |
|---------|-----------|
| `NgModule` | Container grouping related components/services |
| `AppModule` | The root module — every app has one |
| Feature Module | Groups one feature of the app together |
| Shared Module | Reusable components shared across multiple modules |
| Lazy Loading | Load modules only when the user visits that route |
| `loadChildren` | Syntax to set up lazy loading in routes |
| `forRoot()` | Used in root module routing setup |
| `forChild()` | Used in feature module routing setup |

---

[← Previous Chapter](chapter-5-http-client.md) | [Back to Index](../README.md)
