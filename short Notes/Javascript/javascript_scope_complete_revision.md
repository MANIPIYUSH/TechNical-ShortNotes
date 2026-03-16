
# JavaScript Scope – Complete Interview Revision Guide

This document summarizes **all important JavaScript Scope interview questions** from **basic → advanced → tricky output questions** for quick interview revision.

---

# 1. What is Scope in JavaScript?

**Scope** defines where variables and functions are accessible in a program.

It determines:
- Variable visibility
- Variable lifetime
- Accessibility of variables in different parts of code

Example:

```javascript
let name = "Piyush";

function greet(){
  console.log(name);
}

greet();
```

---

# 2. Types of Scope

JavaScript mainly has **three types of scope**.

| Scope Type | Description |
|-------------|-------------|
| Global Scope | Variables accessible everywhere |
| Function Scope | Variables accessible only inside a function |
| Block Scope | Variables accessible only inside `{}` |

---

## Global Scope

Variables declared outside functions belong to **global scope**.

```javascript
let message = "Hello";

function test(){
 console.log(message);
}
```

---

## Function Scope

Variables declared inside a function are **accessible only inside that function**.

```javascript
function test(){
 let age = 25;
}

console.log(age); // Error
```

---

## Block Scope

Variables declared using **let or const inside `{}`** are block scoped.

```javascript
if(true){
 let city = "Delhi";
}

console.log(city); // Error
```

---

# 3. var vs let vs const

| Feature | var | let | const |
|-------|-----|-----|------|
| Scope | Function | Block | Block |
| Redeclaration | Allowed | Not Allowed | Not Allowed |
| Reassignment | Allowed | Allowed | Not Allowed |
| Hoisting | Yes | Yes (TDZ) | Yes (TDZ) |

Example:

```javascript
if(true){
 var a = 10;
 let b = 20;
}

console.log(a); // works
console.log(b); // error
```

---

# 4. Lexical Scope

Lexical scope means **scope depends on where functions are written, not where they are called**.

```javascript
function outer(){
 let a = 10;

 function inner(){
  console.log(a);
 }

 inner();
}
```

Output

```
10
```

---

# 5. Scope Chain

JavaScript searches variables in this order:

```
Current Scope
↓
Outer Scope
↓
Global Scope
```

Example

```javascript
let a = 10;

function outer(){
 let b = 20;

 function inner(){
  console.log(a);
  console.log(b);
 }

 inner();
}
```

---

# 6. Variable Shadowing

Variable shadowing occurs when an **inner variable has the same name as an outer variable**.

```javascript
let x = 10;

function test(){
 let x = 20;
 console.log(x);
}
```

Output

```
20
```

---

# 7. Closures

A **closure** happens when a function remembers variables from its **outer scope even after the outer function has executed**.

```javascript
function counter(){
 let count = 0;

 return function(){
  count++;
  console.log(count);
 }
}

const c = counter();

c();
c();
```

Output

```
1
2
```

Closures are used in:
- Data privacy
- Event handlers
- React hooks
- Memoization

---

# 8. Temporal Dead Zone (TDZ)

The **Temporal Dead Zone** is the time between variable declaration and initialization where the variable **cannot be accessed**.

Applies to:

- let
- const

Example:

```javascript
console.log(a);
let a = 10;
```

Output

```
ReferenceError
```

---

# 9. Hoisting and Scope

Hoisting means **variable declarations move to the top of their scope during compilation**.

Example

```javascript
console.log(a);
var a = 10;
```

Output

```
undefined
```

Equivalent to

```javascript
var a;
console.log(a);
a = 10;
```

---

# 10. Important Interview Questions

### Q1: Does JavaScript use lexical scope or dynamic scope?

JavaScript uses **lexical scope**.

---

### Q2: Can inner functions access outer variables?

Yes.

---

### Q3: Can outer functions access inner variables?

No.

---

### Q4: What happens if JS cannot find a variable in the scope chain?

It throws **ReferenceError**.

---

### Q5: What is illegal shadowing?

When `var` shadows a `let` or `const` variable in the same scope.

---

# 11. Common Output-Based Questions

### Question

```javascript
var a = 10;

function test(){
 console.log(a);
 var a = 20;
}

test();
```

Output

```
undefined
```

---

### Question

```javascript
if(true){
 var a = 10;
}

console.log(a);
```

Output

```
10
```

---

### Question

```javascript
if(true){
 let a = 10;
}

console.log(a);
```

Output

```
ReferenceError
```

---

### Question

```javascript
for(var i=0;i<3;i++){
 setTimeout(()=>console.log(i),100);
}
```

Output

```
3
3
3
```

---

### Question

```javascript
for(let i=0;i<3;i++){
 setTimeout(()=>console.log(i),100);
}
```

Output

```
0
1
2
```

---

# Quick Revision Summary

### Scope Types

- Global Scope
- Function Scope
- Block Scope

### Important Concepts

- Lexical Scope
- Scope Chain
- Variable Shadowing
- Closures
- Temporal Dead Zone
- Hoisting

### Scope Lookup Rule

```
Current Scope
↓
Outer Scope
↓
Global Scope
```

---

This guide covers **all essential JavaScript Scope interview concepts** needed for frontend interviews.
