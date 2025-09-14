To **master the Oracle SE 17 certification exam** (Java SE 17 Developer – 1Z0-829), specifically **Objective 6: Handling Exceptions**, you'll need to **understand Java’s exception hierarchy**, **how control flow is affected by exceptions**, and **how to handle both checked and unchecked exceptions properly**.

---

## ✅ **What You Should Know for This Objective**

### 1. 📚 **Exception Hierarchy in Java**

```
Throwable
├── Error (unchecked)        ❌ Not meant to be caught usually
└── Exception
     ├── Checked Exceptions  ✅ Must be handled or declared
     └── Unchecked Exceptions (RuntimeException) ❗Can be optionally handled
```

### 2. ✅ **Checked vs Unchecked Exceptions vs Errors**

| Type                    | Is it Checked? | Common Examples                               | Should You Catch It?   |
| ----------------------- | -------------- | --------------------------------------------- | ---------------------- |
| **Checked Exception**   | Yes            | `IOException`, `SQLException`                 | ✅ Yes (or declare it)  |
| **Unchecked Exception** | No             | `NullPointerException`, `ArithmeticException` | ⚠️ Optional            |
| **Error**               | No             | `OutOfMemoryError`, `StackOverflowError`      | 🚫 No (serious issues) |

---

### 3. 🔁 **Control Flow with try-catch-finally**

```java
try {
    // Code that may throw an exception
} catch (ExceptionType1 e1) {
    // Handle exception
} catch (ExceptionType2 e2) {
    // Handle another exception
} finally {
    // Always executed (optional)
}
```

**Control Flow:**

* If no exception → `try` completes → `finally` executes (if present).
* If an exception occurs:

  * If it's caught → matching `catch` block runs → `finally` runs.
  * If not caught → method exits → exception propagates → `finally` still runs.

---

### 4. 🔍 **Key Points to Remember for the Exam**

✅ **Only one catch block executes** (the first one matching the exception).
✅ **More specific exceptions must come before general ones.**
✅ **`finally` always runs** unless the JVM exits (`System.exit(0)`) or a fatal error occurs.
✅ You **cannot catch an exception type that is not a subclass of `Throwable`**.
✅ **Checked exceptions must be handled or declared.**

---

## 🧪 Examples with Dry Run

### ✅ **Checked Exception Example**

```java
public void readFile(String path) throws IOException {
    FileReader fr = new FileReader(path);  // IOException is checked
}
```

If you don’t declare or handle the exception, compilation error will occur.

---

### ✅ **Unchecked Exception Example**

```java
public void divide(int a, int b) {
    int result = a / b;  // May throw ArithmeticException (unchecked)
}
```

You **can** catch it, but you're not required to.

---

### ✅ **try-catch-finally Control Flow**

```java
public static void test() {
    try {
        System.out.println("A");
        int x = 1 / 0;  // Throws ArithmeticException
        System.out.println("B");
    } catch (ArithmeticException e) {
        System.out.println("C");
    } finally {
        System.out.println("D");
    }
}
```

**Output:**

```
A
C
D
```

---

### ❌ **Incorrect Catch Order (Compile-time error)**

```java
try {
    // Some code
} catch (Exception e) {
    // General
} catch (IOException e) {  // ❌ Error: unreachable catch block
    // More specific
}
```

---

## 🧠 Quick Quiz (Oracle-style)

1. What happens if an exception occurs in the `try` block but is not caught?
2. Can you catch an `Error`?
3. Does the `finally` block always execute?
4. What happens if `System.exit(0)` is called in a `try` block?

Perfect! Below is a **targeted set of Oracle exam-style questions** (multiple-choice and code-based) covering only the two key objectives:

---

## 🔸 Objective 6.1: Differentiate among **checked exceptions**, **unchecked exceptions**, and **Errors**

## 🔸 Objective 6.2: Create a **try-catch block** and determine how **exceptions alter control flow**

---

### ✅ TOTAL: 10 Questions (with Answers + Explanation)

---

### 🧪 Q1: Which of the following is a **checked exception**?

**A.** `IOException`
**B.** `ArrayIndexOutOfBoundsException`
**C.** `NullPointerException`
**D.** `Error`

> **Answer:** A
> **Explanation:** `IOException` is a checked exception; the rest are unchecked.

---

### 🧪 Q2: Which statement is **true** about Java exception types?

**A.** All exceptions are checked.
**B.** `RuntimeException` is a subclass of `Exception`.
**C.** `Error` is a subclass of `RuntimeException`.
**D.** `IOException` is unchecked.

> **Answer:** B
> **Explanation:** `RuntimeException` extends `Exception` but is unchecked. `IOException` is checked. `Error` is not a subclass of `RuntimeException`.

---

### 🧪 Q3: What will be the output?

```java
public class Test {
    public static void main(String[] args) {
        try {
            System.out.println("1");
            int result = 10 / 0;
            System.out.println("2");
        } catch (ArithmeticException e) {
            System.out.println("3");
        } finally {
            System.out.println("4");
        }
    }
}
```

**A.**

```
1
2
3
4
```

**B.**

```
1
3
4
```

**C.**

```
1
3
```

**D.** Compilation Error

> **Answer:** B
> **Explanation:** Division by zero causes `ArithmeticException`. "2" is skipped. Finally always runs.

---

### 🧪 Q4: Which two are **unchecked exceptions**? *(Choose 2)*

**A.** `ClassNotFoundException`
**B.** `IllegalArgumentException`
**C.** `NumberFormatException`
**D.** `IOException`

> **Answer:** B and C
> **Explanation:** `IllegalArgumentException` and `NumberFormatException` are unchecked exceptions. A and D are checked.

---

### 🧪 Q5: What is the result?

```java
public class Example {
    public static void main(String[] args) {
        try {
            throw new Exception("fail");
        } catch (RuntimeException e) {
            System.out.println("Caught Runtime");
        }
        System.out.println("Done");
    }
}
```

**A.** Caught Runtime
**B.** Done
**C.** Caught Runtime
Done
**D.** Compilation Error

> **Answer:** D
> **Explanation:** `Exception` is a **checked exception** and must be caught or declared. Since it's not caught by the catch block (which is only for `RuntimeException`), this is a **compilation error**.

---

### 🧪 Q6: What is the output?

```java
public class Test {
    public static void main(String[] args) {
        try {
            System.out.println("Try");
            return;
        } catch (Exception e) {
            System.out.println("Catch");
        } finally {
            System.out.println("Finally");
        }
    }
}
```

**A.**

```
Try
Finally
```

**B.**

```
Try
Catch
Finally
```

**C.**

```
Try
```

**D.**

```
Catch
Finally
```

> **Answer:** A
> **Explanation:** `finally` runs even after a `return` in `try`.

---

### 🧪 Q7: What happens if you catch `Throwable`?

**A.** It causes a compile-time error.
**B.** You can catch any exception or error.
**C.** Only checked exceptions are caught.
**D.** JVM will ignore it.

> **Answer:** B
> **Explanation:** You can legally catch `Throwable`, which is the superclass of all exceptions and errors.

---

### 🧪 Q8: Which code will **not compile**?

**A.**

```java
try {
   throw new Exception("Error");
} catch (Exception e) {
   System.out.println("Caught");
}
```

**B.**

```java
try {
   throw new RuntimeException();
} catch (RuntimeException e) {
   System.out.println("Handled");
}
```

**C.**

```java
try {
   throw new IOException();
}
```

**D.**

```java
try {
   int x = 0;
   int y = 10 / x;
} catch (ArithmeticException e) {
   System.out.println("Divide by zero");
}
```

> **Answer:** C
> **Explanation:** A `try` block **must be followed by either `catch`, `finally`, or both**.

---

### 🧪 Q9: Which of the following **must be caught or declared**?

**A.** `ArrayIndexOutOfBoundsException`
**B.** `IllegalArgumentException`
**C.** `NullPointerException`
**D.** `SQLException`

> **Answer:** D
> **Explanation:** `SQLException` is a checked exception. All others are unchecked.

---

### 🧪 Q10: What happens if a `System.exit(0)` is called inside a try block?

**A.** `finally` block will always execute.
**B.** `finally` block is guaranteed to run before exit.
**C.** `finally` block is skipped.
**D.** It throws an error.

> **Answer:** C
> **Explanation:** `System.exit(0)` halts the JVM. The `finally` block **will not** execute.

---

## ✅ Summary

You've now covered **10 Oracle-style MCQs** focused purely on:

* Difference between checked/unchecked/Error
* Try-catch-finally control flow
* Compilation rules

Would you like:

* A **PDF version** of these questions?
* A **coding test-based** version of this?
* Or to move on to the **next objective** in exception handling, like multi-catch or try-with-resources?

Let me know!

