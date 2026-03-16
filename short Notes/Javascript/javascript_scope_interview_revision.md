
# JavaScript Scope – Interview Revision Guide

A quick revision guide covering important **JavaScript Scope interview questions** from **basic to advanced**.

---

# 1. What is Scope in JavaScript?

## Q: What is Scope?
Scope defines **where variables and functions are accessible in the code**.

It determines:
- Variable visibility
- Variable lifetime
- Where variables can be accessed

Example:

```javascript
let name = "Piyush";

function greet() {
  console.log(name);
}

greet();
```

---

# 2. Types of Scope

JavaScript mainly has **three types of scope**:

1. Global Scope
2. Function Scope
3. Block Scope

---

## Global Scope

### Q: What is Global Scope?
Variables declared **outside any function or block** belong to global scope.

Example:

```javascript
let message = "Hello";

function test() {
  console.log(message);
}

test();
```

---

## Function Scope

### Q: What is Function Scope?
Variables declared inside a function are accessible **only within that function**.

Example:

```javascript
function test() {
  let age = 25;
  console.log(age);
}

test();
console.log(age);
```

Output:
ReferenceError

---

## Block Scope

### Q: What is Block Scope?
Variables declared with **let or const inside `{}`** are accessible only within that block.

Example:

```javascript
if (true) {
  let city = "Delhi";
  console.log(city);
}

console.log(city);
```

---

# 3. var vs let vs const

| Keyword | Scope | Redeclaration | Block Scope |
|--------|-------|---------------|-------------|
| var | Function | Allowed | No |
| let | Block | Not Allowed | Yes |
| const | Block | Not Allowed | Yes |

Example:

```javascript
if (true) {
  var a = 10;
  let b = 20;
}

console.log(a); // works
console.log(b); // error
```

---

# 4. Lexical Scope

### Q: What is Lexical Scope?

Lexical scope means **scope is determined by where functions are written in the code**.

Example:

```javascript
function outer() {
  let a = 10;

  function inner() {
    console.log(a);
  }

  inner();
}

outer();
```

Output:
10

---

# 5. Scope Chain

### Q: What is Scope Chain?

When JavaScript searches for a variable it follows:

Current Scope → Outer Scope → Global Scope

Example:

```javascript
let a = 10;

function outer() {
  let b = 20;

  function inner() {
    console.log(a);
    console.log(b);
  }

  inner();
}

outer();
```

---

# 6. Variable Shadowing

### Q: What is Variable Shadowing?

When a variable inside an inner scope has the **same name as an outer scope variable**.

Example:

```javascript
let x = 10;

function test() {
  let x = 20;
  console.log(x);
}

test();
```

Output:
20

---

# 7. Closures

### Q: What is Closure?

A closure occurs when a function **remembers variables from its outer scope even after the outer function has finished executing**.

Example:

```javascript
function counter() {
  let count = 0;

  return function () {
    count++;
    console.log(count);
  };
}

const c = counter();

c();
c();
```

Output:

1  
2

---

# 8. Temporal Dead Zone (TDZ)

### Q: What is Temporal Dead Zone?

The time between **variable declaration and initialization** where the variable cannot be accessed.

Example:

```javascript
console.log(a);
let a = 10;
```

Output:

ReferenceError

---

# 9. Hoisting with Scope

### Q: What is Hoisting?

JavaScript moves **variable and function declarations to the top of their scope during compilation**.

Example:

```javascript
console.log(a);
var a = 10;
```

Output:
undefined

---

# 10. Interview Trick Questions

### Question

```javascript
var a = 10;

function test() {
  console.log(a);
  var a = 20;
}

test();
```

Answer:
undefined

Reason: `var` is hoisted inside the function.

---

### Question

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
```

Output:

3  
3  
3

---

### Question

```javascript
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
```

Output:

0  
1  
2

---

# Quick Revision Summary

Important topics to remember:

- Global Scope
- Function Scope
- Block Scope
- var vs let vs const
- Lexical Scope
- Scope Chain
- Variable Shadowing
- Closures
- Temporal Dead Zone
- Hoisting

Scope lookup order:

Current Scope → Outer Scope → Global Scope
