# Chapter 3 — Routing

[← Back to Index](../README.md)

---

## What is Routing?

**Routing** lets you navigate between different pages (components) in Angular **without the browser reloading**.

In a traditional website, clicking a link loads an entirely new HTML page from the server. In Angular (a **Single Page Application**), only the content changes — the browser never reloads. Angular swaps components in and out instantly.

> **Analogy:** Routing is like a **GPS for your app**. When you go to `/home`, it shows the Home component. When you go to `/profile`, it shows the Profile component. The car (browser) never stops — it just changes destination.

---

## Key Concepts

### 1. `RouterModule` & Routes

You define a **list of routes** — each route maps a URL path to a component.

```typescript
// app-routing.module.ts
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './home/home.component';
import { AboutComponent } from './about/about.component';
import { ProfileComponent } from './profile/profile.component';

const routes: Routes = [
  { path: '',           component: HomeComponent },     // /  → HomeComponent
  { path: 'about',      component: AboutComponent },    // /about → AboutComponent
  { path: 'profile',    component: ProfileComponent },  // /profile → ProfileComponent
  { path: '**',         redirectTo: '' }                // unknown URL → go to Home
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

---

### 2. `<router-outlet>`

This is a **placeholder** in your HTML. Angular replaces it with whichever component matches the current URL.

```html
<!-- app.component.html -->
<app-header></app-header>

<router-outlet></router-outlet>    <!-- matched component goes here -->

<app-footer></app-footer>
```

```
User visits /about
      ↓
Angular sees the route: { path: 'about', component: AboutComponent }
      ↓
<router-outlet> is replaced with AboutComponent's HTML
      ↓
Header and Footer stay the same — only the middle changes
```

---

### 3. `routerLink` — Navigation Without Page Reload

Don't use `href` for internal navigation — it causes a full page reload.
Use `routerLink` instead — it navigates instantly without reloading.

```html
<!-- ❌ Bad — causes full page reload -->
<a href="/about">About</a>

<!-- ✅ Good — Angular navigation, no reload -->
<a routerLink="/about">About</a>
<a routerLink="/profile">Profile</a>

<!-- Highlight the active link automatically -->
<a routerLink="/about" routerLinkActive="active-link">About</a>
```

---

### 4. Route Parameters

Sometimes you need to pass **dynamic data in the URL** — like a user ID or product ID.

```typescript
// Define route with a parameter (:id is the dynamic part)
{ path: 'student/:id', component: StudentDetailComponent }
```

```html
<!-- Navigate with a parameter -->
<a [routerLink]="['/student', student.id]">View Student</a>
```

```typescript
// Read the parameter in the component
import { ActivatedRoute } from '@angular/router';

export class StudentDetailComponent implements OnInit {
  studentId: number;

  constructor(private route: ActivatedRoute) {}

  ngOnInit() {
    this.studentId = this.route.snapshot.params['id'];
    // now fetch student data using this ID
    console.log("Loading student:", this.studentId);
  }
}
```

---

### 5. Programmatic Navigation

Navigate from TypeScript code (not just from HTML links) — useful after form submissions, login, etc.

```typescript
import { Router } from '@angular/router';

export class LoginComponent {

  constructor(private router: Router) {}

  onLogin() {
    // ... verify credentials ...
    this.router.navigate(['/dashboard']);          // go to /dashboard
    this.router.navigate(['/student', 5]);         // go to /student/5
    this.router.navigateByUrl('/home');            // alternative syntax
  }
}
```

---

## Route Guards

**Guards** control **who can access which routes**. They decide whether a user is allowed to navigate to a page.

> **Analogy:** A guard is like a **bouncer at a club door** — they check if you're allowed in before letting you through.

### Common Use Cases

| Situation | Guard to use |
|-----------|-------------|
| Only logged-in users can enter | `CanActivate` |
| Only admins can access admin panel | `CanActivate` |
| Warn user about unsaved form data | `CanDeactivate` |
| Pre-load data before showing a page | `Resolve` |

### Creating a Guard

```typescript
import { Injectable } from '@angular/core';
import { CanActivate, Router } from '@angular/router';
import { AuthService } from './auth.service';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {

  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canActivate(): boolean {
    if (this.authService.isLoggedIn()) {
      return true;                          // allow navigation
    } else {
      this.router.navigate(['/login']);     // redirect to login
      return false;                         // block navigation
    }
  }
}
```

### Applying a Guard to a Route

```typescript
const routes: Routes = [
  { path: 'dashboard', component: DashboardComponent, canActivate: [AuthGuard] },
  { path: 'admin',     component: AdminComponent,     canActivate: [AuthGuard] },
  { path: 'login',     component: LoginComponent },    // no guard — public
];
```

```
User visits /dashboard
      ↓
Angular runs AuthGuard.canActivate()
      ↓
Is user logged in?
  YES → show DashboardComponent
  NO  → redirect to /login
```

---

## Lazy Loading

By default, Angular loads **all modules at startup** — even ones the user might never visit. This slows down the initial load time.

**Lazy Loading** means loading a module **only when the user actually navigates to that route**.

> **Analogy:** Instead of downloading all episodes of a show at once, you only download the episode you're about to watch. Much faster!

### Without Lazy Loading (everything loads at start)
```
App starts → loads Home + Dashboard + Admin + Settings all at once → SLOW
```

### With Lazy Loading (loads on demand)
```
App starts → loads only Home → FAST
User visits /admin → loads Admin module only when needed
```

### Setting Up Lazy Loading

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '',      component: HomeComponent },          // loaded immediately

  // Admin module loads only when user visits /admin
  {
    path: 'admin',
    loadChildren: () =>
      import('./admin/admin.module').then(m => m.AdminModule)
  },

  // Settings module loads only when user visits /settings
  {
    path: 'settings',
    loadChildren: () =>
      import('./settings/settings.module').then(m => m.SettingsModule)
  }
];
```

### Benefits of Lazy Loading

| Benefit | What it means |
|---------|--------------|
| **Faster startup** | Initial bundle is smaller — app loads quicker |
| **Better performance** | Users don't download code they never use |
| **On-demand loading** | Features load only when required |

---

## Summary

| Concept | What it does |
|---------|-------------|
| `Routes` array | Maps URLs to components |
| `<router-outlet>` | Placeholder where matched component appears |
| `routerLink` | Navigate without page reload |
| Route parameters | Pass dynamic data in the URL (`:id`) |
| `Router.navigate()` | Navigate from TypeScript code |
| Route Guards | Control access to routes |
| Lazy Loading | Load modules only when needed |

---

[← Previous Chapter](chapter-2-services-and-di.md) | [Back to Index](../README.md) | [Next Chapter →](chapter-4-reactive-forms.md)
