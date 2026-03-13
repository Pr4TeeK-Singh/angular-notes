# Chapter 2 — Services & Dependency Injection

[← Back to Index](../README.md)

---

## What is a Service?

A **Service** is a TypeScript class whose job is to handle **logic and data** — things that don't belong in a component.

Components should only care about **displaying the UI**. Everything else — fetching data, calculations, sharing data between pages — should go into a service.

> **Analogy:** A component is like a **waiter** (takes orders, shows results). A service is like the **kitchen** (does the actual cooking/processing). The waiter doesn't cook — they just deliver.

---

## Why Do Services Exist?

### The Problem Without Services

Imagine fetching data, calculating results, and managing state all inside a component:

```typescript
export class LandComponent {
  lands = [];

  constructor() {
    // fetching data inside component — BAD
    this.lands = this.fetchFromDatabase();
  }

  fetchFromDatabase() {
    // database call logic here
    return ["Land A", "Land B"];
  }

  calculateSellPercentage(land) {
    // calculation logic here
  }
}
```

Problems:
- Component becomes **huge and messy**
- **Cannot reuse** this logic in another component
- **Hard to test** — logic is buried inside the component
- If two components need the same data, you have to **duplicate code**

---

### The Solution With Services

Move all logic into a dedicated service:

```typescript
// land.service.ts — all data logic here
@Injectable({ providedIn: 'root' })
export class LandService {

  getLands() {
    return ["Land A", "Land B"];
  }

  calculateSellPercentage(sold, total) {
    return (sold / total) * 100;
  }
}

// land.component.ts — only UI logic here
export class LandComponent {
  lands = [];

  constructor(private landService: LandService) {  // Angular injects it
    this.lands = this.landService.getLands();        // just ask the service
  }
}
```

Now the component is **clean and focused** — it just asks the service for what it needs.

---

## Creating a Service

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'       // makes this service available everywhere
})
export class UserService {

  private users = ["Alice", "Bob", "Charlie"];

  getUsers() {
    return this.users;
  }

  addUser(name: string) {
    this.users.push(name);
  }
}
```

### The `@Injectable` Decorator

`@Injectable()` marks a class as a service that can be **injected** (provided) into other classes.

| Property | What it means |
|----------|--------------|
| `providedIn: 'root'` | One shared instance for the whole app (most common) |
| `providedIn: SomeModule` | Only available within that specific module |

---

## What is Dependency Injection (DI)?

**Dependency Injection** means: instead of creating objects yourself, you **ask Angular to provide them for you**.

### Without DI (you create everything manually)

```typescript
export class OrderComponent {
  private userService: UserService;
  private orderService: OrderService;

  constructor() {
    this.userService = new UserService();    // manually creating — bad!
    this.orderService = new OrderService();  // tight coupling
  }
}
```

Problems:
- **Tightly coupled** — `OrderComponent` is responsible for creating its dependencies
- If `UserService` constructor changes — you have to update every class that creates it
- **Hard to test** — you can't easily swap in a fake service for testing

---

### With DI (Angular provides them)

```typescript
export class OrderComponent {

  constructor(
    private userService: UserService,    // Angular creates and injects it
    private orderService: OrderService   // Angular creates and injects it
  ) { }

  showOrders() {
    const users = this.userService.getUsers();
    // use the service
  }
}
```

Angular sees that `OrderComponent` needs a `UserService`, **creates one (or reuses an existing one)**, and passes it in automatically.

---

## How DI Works — Step by Step

```
1. You declare a service with @Injectable
        ↓
2. Angular registers it in its DI container (Injector)
        ↓
3. Component asks for the service in its constructor
        ↓
4. Angular finds the service in the container and provides it
        ↓
5. Component uses the service — never creates it itself
```

---

## Sharing Data Between Components Using a Service

One of the most useful things services do is **share data across multiple components**.

Since `providedIn: 'root'` creates only **one instance** for the whole app, all components share the exact same service object.

```typescript
@Injectable({ providedIn: 'root' })
export class CartService {
  private cartItems = [];

  addItem(item) {
    this.cartItems.push(item);
  }

  getItems() {
    return this.cartItems;
  }

  getCount() {
    return this.cartItems.length;
  }
}
```

```typescript
// ProductComponent adds items to cart
export class ProductComponent {
  constructor(private cartService: CartService) {}

  addToCart(product) {
    this.cartService.addItem(product);   // adds to shared cart
  }
}

// HeaderComponent shows cart count
export class HeaderComponent {
  constructor(private cartService: CartService) {}

  get cartCount() {
    return this.cartService.getCount();  // reads from same shared cart
  }
}
```

Both components use the **same CartService instance** — so when `ProductComponent` adds an item, `HeaderComponent` sees the updated count.

---

## Without DI vs With DI

| | Without DI | With DI |
|--|-----------|---------|
| Object creation | You do it manually | Angular does it |
| Instances | Each component creates its own | One shared instance |
| Coupling | Tight | Loose |
| Testing | Hard | Easy (inject mock service) |
| Code reuse | Low | High |

---

## Generating a Service with Angular CLI

```bash
ng generate service services/user
# or shorthand:
ng g s services/user
```

This creates `user.service.ts` with the `@Injectable` decorator already set up.

---

[← Previous Chapter](chapter-1-components.md) | [Back to Index](../README.md) | [Next Chapter →](chapter-3-routing.md)
