# Chapter 5 — HTTP Client & Observables

[← Back to Index](../README.md)

---

## What is HTTP Client?

`HttpClient` is an Angular service that lets your app **talk to a backend server** — fetching data, saving records, updating or deleting them.

Almost every real app needs to communicate with a server. `HttpClient` makes this easy.

> **Analogy:** `HttpClient` is like a **messenger**. You write a request ("give me all users"), the messenger delivers it to the server, and brings back the response.

---

## Setting Up

First, add `HttpClientModule` to your app module:

```typescript
// app.module.ts
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  imports: [
    HttpClientModule    // add this
  ]
})
export class AppModule { }
```

Then inject `HttpClient` into your service:

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class StudentService {

  private apiUrl = 'https://api.example.com/students';

  constructor(private http: HttpClient) { }    // inject HttpClient
}
```

---

## Common HTTP Requests

### GET — Fetch data from server

```typescript
getStudents() {
  return this.http.get(this.apiUrl);
  // sends: GET https://api.example.com/students
}

getStudentById(id: number) {
  return this.http.get(`${this.apiUrl}/${id}`);
  // sends: GET https://api.example.com/students/5
}
```

---

### POST — Send new data to server

```typescript
addStudent(student: any) {
  return this.http.post(this.apiUrl, student);
  // sends: POST https://api.example.com/students
  // body: { name: "John", age: 20 }
}
```

---

### PUT — Update existing data

```typescript
updateStudent(id: number, student: any) {
  return this.http.put(`${this.apiUrl}/${id}`, student);
  // sends: PUT https://api.example.com/students/5
  // body: updated student data
}
```

---

### DELETE — Remove data

```typescript
deleteStudent(id: number) {
  return this.http.delete(`${this.apiUrl}/${id}`);
  // sends: DELETE https://api.example.com/students/5
}
```

---

### Summary of HTTP Methods

| Method | Purpose | Example |
|--------|---------|---------|
| `GET` | Fetch/read data | Get all students |
| `POST` | Create new data | Add a new student |
| `PUT` | Update existing data | Edit student details |
| `DELETE` | Remove data | Delete a student |

---

## RxJS Observables

Here's the important bit — when you send an HTTP request, the response doesn't come back instantly. The server takes time. Angular handles this using **Observables**.

### What is an Observable?

An **Observable** is like a **subscription to a delivery**. You subscribe, and when the data arrives, you get notified.

> **Analogy:** Ordering food online. You place the order (subscribe), go do other things, and when the food arrives (data comes back), you're notified.

```typescript
// Observable = a "stream" of data that arrives in the future
const data$ = this.http.get('https://api.example.com/students');

// Nothing happens until you SUBSCRIBE
data$.subscribe(data => {
  console.log(data);   // this runs when the data arrives
});
```

The `$` at the end of `data$` is a **naming convention** for Observables — just a reminder that it's a stream, not a plain value.

---

### Using `subscribe()`

`subscribe()` has 3 optional callbacks:

```typescript
this.studentService.getStudents().subscribe({
  next: (data) => {
    // ✅ runs when data arrives successfully
    this.students = data;
    console.log('Students loaded:', data);
  },
  error: (err) => {
    // ❌ runs if something went wrong
    console.error('Error fetching students:', err);
  },
  complete: () => {
    // ✅ runs when the Observable finishes (optional)
    console.log('Done loading');
  }
});
```

---

## Putting It All Together — Full Example

### Service

```typescript
// student.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({ providedIn: 'root' })
export class StudentService {

  private apiUrl = 'https://api.example.com/students';

  constructor(private http: HttpClient) { }

  getAll() {
    return this.http.get<Student[]>(this.apiUrl);
  }

  getById(id: number) {
    return this.http.get<Student>(`${this.apiUrl}/${id}`);
  }

  create(student: Student) {
    return this.http.post<Student>(this.apiUrl, student);
  }

  update(id: number, student: Student) {
    return this.http.put<Student>(`${this.apiUrl}/${id}`, student);
  }

  delete(id: number) {
    return this.http.delete(`${this.apiUrl}/${id}`);
  }
}
```

### Component

```typescript
// student-list.component.ts
import { Component, OnInit } from '@angular/core';
import { StudentService } from '../services/student.service';

@Component({
  selector: 'app-student-list',
  templateUrl: './student-list.component.html'
})
export class StudentListComponent implements OnInit {

  students = [];
  errorMessage = '';

  constructor(private studentService: StudentService) { }

  ngOnInit() {
    this.loadStudents();     // load data when component starts
  }

  loadStudents() {
    this.studentService.getAll().subscribe({
      next: (data) => {
        this.students = data;
      },
      error: (err) => {
        this.errorMessage = 'Failed to load students.';
      }
    });
  }

  deleteStudent(id: number) {
    this.studentService.delete(id).subscribe({
      next: () => {
        this.loadStudents();   // refresh list after delete
      }
    });
  }
}
```

### Template

```html
<!-- student-list.component.html -->
<h2>Students</h2>

<p *ngIf="errorMessage" style="color:red">{{ errorMessage }}</p>

<ul>
  <li *ngFor="let student of students">
    {{ student.name }}
    <button (click)="deleteStudent(student.id)">Delete</button>
  </li>
</ul>
```

---

## Typing HTTP Responses

You can tell Angular what type of data to expect from the server — this gives you autocomplete and type safety:

```typescript
// Define the shape of the data
interface Student {
  id: number;
  name: string;
  email: string;
}

// Tell http.get what type to expect
getStudents() {
  return this.http.get<Student[]>(this.apiUrl);   // returns Observable<Student[]>
}
```

---

## Summary

| Concept | What it is |
|---------|-----------|
| `HttpClient` | Angular's tool for sending HTTP requests |
| `HttpClientModule` | Must be imported in `app.module.ts` |
| `GET` | Fetch data |
| `POST` | Create data |
| `PUT` | Update data |
| `DELETE` | Delete data |
| `Observable` | A stream that delivers data asynchronously |
| `subscribe()` | Start listening to an Observable |

---

[← Previous Chapter](chapter-4-reactive-forms.md) | [Back to Index](../README.md) | [Next Chapter →](chapter-6-modules.md)
