Great! Let’s dive into mastering the **Oracle SE-17 exam** concept:

## ✅ **"Create and invoke a method that throws an exception"**

This concept is part of **Exception Handling in Java**, and is very important for Java exams and interviews.

---

## 🔸 What You Need to Know:

### ✅ You can create a method that **throws**:

* **Checked exceptions** (like `IOException`)
* **Unchecked exceptions** (like `IllegalArgumentException`, `NullPointerException`)

You must either:

* **Declare** the exception using `throws` in the method signature (**for checked exceptions**), or
* **Throw** it directly using `throw new` keyword (**for both checked & unchecked**)

---

## ✅ Syntax Summary:

### 🔹 Declaring a method that throws a checked exception:

```java
public void readFile() throws IOException {
    // code that might throw IOException
}
```

### 🔹 Throwing an exception inside a method:

```java
public void validateAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("Age cannot be negative");
    }
}
```

---

## ✅ STEP-BY-STEP EXAMPLES

---

### 🔸 Example 1: Checked Exception (throws keyword)

```java
import java.io.*;

public class FileDemo {

    // Method that throws a checked exception
    public void readFile() throws IOException {
        FileReader fr = new FileReader("data.txt");
        System.out.println("File opened successfully.");
    }

    public static void main(String[] args) {
        FileDemo obj = new FileDemo();

        try {
            obj.readFile();  // must be handled with try-catch
        } catch (IOException e) {
            System.out.println("Exception: " + e.getMessage());
        }
    }
}
```

🧠 **Explanation**:

* `readFile()` **declares** that it may throw `IOException`.
* Main method uses `try-catch` to **handle** it.

---

### 🔸 Example 2: Unchecked Exception (no need to declare)

```java
public class ValidateDemo {

    public void validateMarks(int marks) {
        if (marks < 0) {
            throw new IllegalArgumentException("Marks cannot be negative!");
        }
        System.out.println("Valid Marks: " + marks);
    }

    public static void main(String[] args) {
        ValidateDemo v = new ValidateDemo();
        v.validateMarks(-5); // This will throw the exception at runtime
    }
}
```

🧠 **Explanation**:

* `IllegalArgumentException` is **unchecked**, no `throws` required.
* If input is invalid, exception is **thrown manually** using `throw`.

---

### 🔸 Example 3: Create Your Own Custom Exception

```java
class InvalidAgeException extends Exception {
    public InvalidAgeException(String msg) {
        super(msg);
    }
}

public class CustomExceptionDemo {

    public void checkAge(int age) throws InvalidAgeException {
        if (age < 18) {
            throw new InvalidAgeException("Age must be 18+");
        }
        System.out.println("Access granted.");
    }

    public static void main(String[] args) {
        CustomExceptionDemo obj = new CustomExceptionDemo();
        try {
            obj.checkAge(16);
        } catch (InvalidAgeException e) {
            System.out.println("Caught: " + e.getMessage());
        }
    }
}
```

🧠 **Explanation**:

* `InvalidAgeException` is a **custom checked exception**.
* Declared using `throws`, handled with `try-catch`.

---

## ✅ Summary Table

| Type                | Needs `throws`? | Example Exception                                  | Example Use                               |
| ------------------- | --------------- | -------------------------------------------------- | ----------------------------------------- |
| Checked Exception   | ✅ Yes           | `IOException`, `SQLException`                      | File handling, database connections       |
| Unchecked Exception | ❌ No            | `NullPointerException`, `IllegalArgumentException` | Logic errors, invalid arguments           |
| Custom Exception    | ✅ Yes (usually) | `InvalidAgeException`                              | Business rule validations (ex: login age) |

---

## ✅ Mini Quiz (Practice)

### 🔹 Q1. What happens if a checked exception is thrown and not declared or caught?

**Answer:** Compilation error

---

### 🔹 Q2. Is the following valid?

```java
public void test() {
    throw new ArithmeticException("Error");
}
```

**Answer:** ✅ Yes (unchecked exception, no need for `throws`)

---

Here are **Oracle SE-17 style exam questions** focused on the concept:

## ✅ **"Create and Invoke a Method that Throws an Exception"**

These questions reflect **real exam patterns**: multiple choice, code snippets, and output prediction.

---

## 📝 PART A: Multiple Choice Questions (MCQs)

---

### 🔹 **Q1. What is the correct way to declare a method that may throw a checked exception?**

A. `public void readData() throw IOException`
B. `public void readData() throws IOException`
C. `public void readData() IOException`
D. `public throws IOException readData()`

✅ **Correct Answer:** **B**

---

### 🔹 **Q2. Which of the following exceptions must be either caught or declared?**

A. `ArithmeticException`
B. `IllegalArgumentException`
C. `IOException`
D. `NullPointerException`

✅ **Correct Answer:** **C**

---

### 🔹 **Q3. What will be the output of the following code?**

```java
public class Test {
    public static void riskyMethod() throws IOException {
        throw new IOException("File error");
    }

    public static void main(String[] args) {
        riskyMethod(); // Line A
    }
}
```

A. Compilation error at Line A
B. Runtime error
C. No output
D. Prints "File error"

✅ **Correct Answer:** **A**

🧠 **Explanation:** Checked exceptions like `IOException` must be either caught or declared using `throws` in `main`.

---

### 🔹 **Q4. Which keyword is used to throw an exception explicitly in Java?**

A. `throws`
B. `catch`
C. `throw`
D. `final`

✅ **Correct Answer:** **C**

---

## 🧪 PART B: Output/Behavior-Based Questions

---

### 🔹 **Q5. What will be the result of executing this code?**

```java
public class Example {
    static void test(int n) {
        if (n < 0)
            throw new IllegalArgumentException("Negative number");
        System.out.println("Number is: " + n);
    }

    public static void main(String[] args) {
        test(-1);
    }
}
```

A. Number is: -1
B. Prints nothing
C. Compilation error
D. Runtime exception with message "Negative number"

✅ **Correct Answer:** **D**

---

### 🔹 **Q6. What happens when a method declares `throws IOException` but never throws it?**

```java
public void dummy() throws IOException {
    System.out.println("Hello");
}
```

A. Compilation error
B. Runtime error
C. Runs fine
D. Only prints "IOException"

✅ **Correct Answer:** **C**

🧠 **Explanation:** Declaring an exception does not force it to be thrown.

---

## 💻 PART C: Code Completion

---

### 🔹 **Q7. Fill in the blanks to complete the code that throws a custom exception.**

```java
class MyException extends ________ {
    MyException(String msg) {
        super(msg);
    }
}

public class Test {
    public void check(int x) throws ________ {
        if (x < 0)
            throw new MyException("Invalid input");
    }
}
```

✅ **Answer:**

```java
class MyException extends Exception {
    ...
}

public class Test {
    public void check(int x) throws MyException {
        ...
    }
}
```

---

### 🔹 **Q8. Complete the try-catch block to handle an IOException:**

```java
public class Demo {
    public static void readFile() throws IOException {
        FileReader fr = new FileReader("test.txt");
    }

    public static void main(String[] args) {
        ______ {
            readFile();
        } ______ (IOException e) {
            System.out.println("Handled: " + e);
        }
    }
}
```

✅ **Answer:**

```java
try {
    readFile();
} catch (IOException e) {
    ...
}
```

---

## ✅ Summary of Focus Areas for Exam

| Topic                     | Likely Questions                       |
| ------------------------- | -------------------------------------- |
| `throw` vs `throws`       | Syntax-based MCQs                      |
| Checked vs Unchecked      | Identification & compilation questions |
| Try-catch structure       | Output-based questions                 |
| Custom Exception          | Fill in the blanks/code complete       |
| Invoking throwing methods | Output/compilation errors              |

---

Would you like:

* A **mock test PDF**?
* A **timed quiz** format?
* Or **interactive flashcards** to practice these?

Let me know how you’d like to study!

