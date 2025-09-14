Excellent! Let’s now dive into these **three important Java SE 17 concepts** and build your mastery step-by-step:

---

## ✅ Goal: Master These Concepts

1. **Use local variable type inference (`var`)**
2. **Use type casting and promotion**
3. **Distinguish object reference variables and primitive variables**

---

## ✅ 1. **Use Local Variable Type Inference (`var`)**

### 🔹 What is `var`?

* Introduced in **Java 10**
* Allows the **compiler to infer the type** of a local variable based on the assigned value.

### ✅ Examples:

```java
var name = "Ajith";     // inferred as String
var age = 21;           // inferred as int
var price = 15.75f;     // inferred as float
```

### ⚠️ Rules and Restrictions:

* Only for **local variables**, **loop variables**, or **try-with-resources**.
* Must **assign a value during declaration**.
* Can’t assign `null` directly (because type can't be inferred).

### ❌ Invalid Usage:

```java
var x;           // ❌ Error: no initializer
var y = null;    // ❌ Error: cannot infer type from null
```

### ✅ For-each with `var`:

```java
List<String> list = List.of("Java", "Python");
for (var lang : list) {
    System.out.println(lang);
}
```

---

## ✅ 2. **Use Type Casting and Promotion**

### 🔹 Type Casting

**Converting one data type to another**

#### 🔸 Widening (Implicit) – Safe

```java
int a = 10;
double b = a; // OK, int to double
```

#### 🔸 Narrowing (Explicit) – Risky, might lose data

```java
double x = 9.99;
int y = (int) x; // y = 9
```

### 🔹 Type Promotion in Expressions

In mixed-type arithmetic:

* Smaller types (`byte`, `short`, `char`) are **promoted to `int`**.
* Result follows the **largest type** involved.

#### Example:

```java
byte b = 10;
byte c = 20;
// byte d = b + c;  // ❌ Error: result is int
int d = b + c;     // ✅ OK
```

### 🧪 Try This:

```java
char ch = 'A';
int result = ch + 2;
System.out.println(result); // 67
```

---

## ✅ 3. **Distinguish Object Reference vs Primitive Variables**

### 🔹 Primitive Variables:

* Store **actual values**
* Types: `int`, `double`, `char`, `boolean`, etc.
* Stored on **stack memory**

#### Example:

```java
int a = 5;
int b = a;
b = 10;
System.out.println(a); // 5 (unchanged)
```

---

### 🔹 Object Reference Variables:

* Store **memory address** of the object (reference)
* Types: `String`, `Array`, `Scanner`, custom classes
* Reference in **stack**, object in **heap**

#### Example:

```java
String str1 = "Java";
String str2 = str1;
str2 = "Python";
System.out.println(str1); // "Java"
```

### 🔹 Key Differences:

| Feature         | Primitive       | Object Reference          |
| --------------- | --------------- | ------------------------- |
| Stores          | Actual value    | Memory address            |
| Memory Location | Stack           | Stack + Heap              |
| Example Types   | `int`, `double` | `String`, `Array`, `List` |
| Mutability      | Immutable       | Depends on object         |

---

## 🧪 Practice Challenge (Try Writing Code for These)

1. Use `var` to declare:

   * a `String`, an `int`, and a `List<String>`
2. Convert `double` to `int` with casting.
3. Demonstrate object vs primitive behavior in assignment.

---

## 🧠 Reinforce with a Quick Quiz

**Q1.** What is the output?

```java
var x = 5;
var y = 2.5;
System.out.println(x + y);
```

✅ Output: `7.5` (`x` is `int`, `y` is `double`, so result is `double`)

**Q2.** Which of the following is **true** about `var`?

A) `var` is a data type
B) `var` can be used in method parameters
C) `var` works only with local variables
D) `var` means dynamic typing like in Python

✅ Answer: **C**

---

## 🎓 Resources for Practice

* 💻 [JDoodle](https://www.jdoodle.com) or [Repl.it](https://replit.com) – for hands-on code
* 📘 [Oracle Docs on var](https://docs.oracle.com/en/java/javase/17/language/using-var.html)
* 🎥 [Java var Keyword – Apna College](https://www.youtube.com/watch?v=bhhWHDGfjc0)

---
Awesome! Here's your full **🧩 10-question quiz with correct answers and explanations** for:

> ✅ `var`, Type Casting & Promotion, Object vs Primitive Variables

---

## ✅ Java Quiz: Answers + Explanations

---

### **Q1. What is the output of this code?**

```java
var x = 10;
var y = 5.5;
System.out.println(x + y);
```

✅ **A) 15.5**
➡ `x` is inferred as `int`, `y` as `double`. Result is promoted to `double`.

---

### **Q2. Which of the following uses `var` incorrectly?**

✅ **B) var x;**
➡ ❌ You must initialize `var` when declaring. Type can't be inferred otherwise.

---

### **Q3. What will be the inferred type of `val`?**

```java
var val = 3.14f;
```

✅ **B) float**
➡ The `f` suffix explicitly marks the literal as a `float`.

---

### **Q4. What is the result of this code?**

```java
double d = 10.5;
int x = (int) d;
System.out.println(x);
```

✅ **C) 10**
➡ Explicit casting drops the decimal part (truncates, not rounds).

---

### **Q5. What will happen?**

```java
byte a = 10;
byte b = 20;
byte c = a + b;
System.out.println(c);
```

✅ **B) Compilation Error**
➡ `a + b` promotes to `int`. Assigning to `byte` needs explicit cast:

```java
byte c = (byte)(a + b); // ✅
```

---

### **Q6. What is the output of this?**

```java
char ch = 65;
System.out.println(ch);
```

✅ **A) A**
➡ `65` is the Unicode/ASCII value of `'A'`.

---

### **Q7. What is true about object reference variables?**

✅ **C) They hold the address of an object**
➡ They store references (memory addresses), not actual values.

---

### **Q8. Which one is a primitive type?**

✅ **C) int**
➡ Others (`ArrayList`, `String`, `Scanner`) are **object types** from Java libraries.

---

### **Q9. Which of the following demonstrates object reference behavior?**

✅ **B)**

```java
String s1 = "Java";
String s2 = s1;
s2 = "Python";
System.out.println(s1); // Prints: Java
```

➡ `s2` was just a reference copy. Reassigning it doesn't change `s1`.

---

### **Q10. What will happen?**

```java
var n = null;
```

✅ **B) Error – Cannot infer type**
➡ Java compiler cannot determine the type of `null`, so it throws a compile-time error.

---

## 🎯 Final Score Guide

* **9–10 correct** ➤ 🚀 Excellent! You're ready to build on these concepts
* **7–8 correct** ➤ 💪 Good grasp – just revise the tricky rules
* **<7 correct** ➤ 🔁 Revisit examples and write small code snippets

---

Would you like:

* A **PDF copy** of this quiz?
* A **mini coding challenge** to reinforce this?
* Or move on to the **next Java SE 17 concept**?

