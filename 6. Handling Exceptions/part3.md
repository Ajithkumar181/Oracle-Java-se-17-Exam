Here’s a **clear and practical guide** to help you learn and master the **Common Exception Types** for the **SE17 Exam** (Standard Edition Java certification-level or academic syllabus). These exceptions are commonly asked in coding exams, viva, and interviews.

---

### ✅ **1. ArithmeticException**

Occurs when an exceptional arithmetic condition has occurred (like divide by zero).

```java
public class ArithmeticExample {
    public static void main(String[] args) {
        int a = 10, b = 0;
        int result = a / b; // Throws ArithmeticException
        System.out.println(result);
    }
}
```

**Key Point:** Only occurs in **integer division**, not in floating point division.

---

### ✅ **2. ArrayIndexOutOfBoundsException**

Occurs when you try to access an invalid index in an array.

```java
public class ArrayIndexExample {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30};
        System.out.println(arr[3]); // Invalid index: 0-based, so 3 is out of bounds
    }
}
```

**Tip:** Always loop till `arr.length - 1`.

---

### ✅ **3. NullPointerException**

Occurs when you try to use a `null` reference like calling a method or accessing a field.

```java
public class NullPointerExample {
    public static void main(String[] args) {
        String str = null;
        System.out.println(str.length()); // NullPointerException
    }
}
```

**Tip:** Use null checks before accessing members.

---

### ✅ **4. NumberFormatException**

Thrown when trying to convert a `String` into a number, but the string doesn’t have a valid numeric format.

```java
public class NumberFormatExample {
    public static void main(String[] args) {
        String s = "abc";
        int num = Integer.parseInt(s); // NumberFormatException
    }
}
```

**Tip:** Always validate strings before parsing.

---

### ✅ **5. IllegalArgumentException**

Occurs when a method receives an illegal or inappropriate argument.

```java
public class IllegalArgumentExample {
    public static void setAge(int age) {
        if (age < 0)
            throw new IllegalArgumentException("Age can't be negative");
        System.out.println("Age is " + age);
    }

    public static void main(String[] args) {
        setAge(-5); // Throws IllegalArgumentException
    }
}
```

**Usage:** Good for custom validations inside methods.

---

## ✅ Checked Exceptions

These **must be either caught or declared using `throws`** in method signatures.

---

### ✅ **6. IOException**

This is the **superclass for input/output-related exceptions**. It must be handled during file, stream operations.

```java
import java.io.*;

public class IOExceptionExample {
    public static void main(String[] args) {
        try {
            FileReader fr = new FileReader("myfile.txt"); // File may not exist
        } catch (IOException e) {
            System.out.println("IO error: " + e);
        }
    }
}
```

---

### ✅ **7. FileNotFoundException**

A subclass of `IOException`. It occurs if the file you try to open doesn’t exist.

```java
import java.io.*;

public class FileNotFoundExample {
    public static void main(String[] args) {
        try {
            FileInputStream fis = new FileInputStream("notfound.txt"); // File doesn't exist
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + e.getMessage());
        }
    }
}
```

---

### 📝 Summary Table

| Exception                      | Type    | Cause                             |
| ------------------------------ | ------- | --------------------------------- |
| ArithmeticException            | Runtime | Divide by zero                    |
| ArrayIndexOutOfBoundsException | Runtime | Accessing invalid array index     |
| NullPointerException           | Runtime | Using null object                 |
| NumberFormatException          | Runtime | Parsing invalid numeric string    |
| IllegalArgumentException       | Runtime | Invalid argument passed to method |
| IOException                    | Checked | General input/output failures     |
| FileNotFoundException          | Checked | File does not exist               |

---

Great! Below are the **practice questions with detailed solutions** based on **Common Exception Types** for the **Oracle SE-17 Exam**:

---

## ✅ PRACTICE QUESTIONS WITH SOLUTIONS

---

### 🔹 **Q1. What will be the output of the following code?**

```java
public class Test1 {
    public static void main(String[] args) {
        int x = 10;
        int y = 0;
        System.out.println(x / y);
    }
}
```

**Answer:** ❌ **ArithmeticException**

**Explanation:** Division by zero in integers throws `ArithmeticException`.

---

### 🔹 **Q2. Identify the exception thrown by the following code:**

```java
public class Test2 {
    public static void main(String[] args) {
        int[] nums = {1, 2, 3};
        System.out.println(nums[5]);
    }
}
```

**Answer:** ✅ **ArrayIndexOutOfBoundsException**

**Explanation:** The array size is 3 (index 0 to 2). Index 5 is out of bounds.

---

### 🔹 **Q3. What type of exception is `IOException`?**

**Answer:** ✅ **Checked**

**Explanation:** All `IOException` and its subclasses must be either caught or declared using `throws`.

---

### 🔹 **Q4. Which of the following scenarios will throw `NumberFormatException`?**

```java
String str = "123a";
int num = Integer.parseInt(str);
```

**Answer:** ✅ **If the string contains non-digit characters**

**Explanation:** `"123a"` is not a valid integer string. So parsing fails.

---

### 🔹 **Q5. Which exception is thrown when a method receives an inappropriate argument?**

**Answer:** ✅ **IllegalArgumentException**

**Explanation:** This is used to indicate that a method has been passed an illegal or inappropriate argument.

---

### 🔹 **Q6. Fill in the blanks: `FileNotFoundException` is a subclass of \_\_\_\_\_\_\_\_\_\_ and is a \_\_\_\_\_\_\_\_\_\_ exception.**

**Answer:** ✅ **IOException, checked**

**Explanation:** `FileNotFoundException` is a subclass of `IOException`, which is a checked exception.

---

### 🔹 **Q7. What is the output of the following code?**

```java
public class Test7 {
    public static void main(String[] args) {
        String s = null;
        System.out.println(s.length());
    }
}
```

**Answer:** ❌ **NullPointerException**

**Explanation:** You cannot call `length()` on a `null` reference.

---

### 🔹 **Q8. What happens when the following code is executed?**

```java
public class Test8 {
    public static void main(String[] args) {
        String str = "abc";
        int val = Integer.parseInt(str);
        System.out.println(val);
    }
}
```

**Answer:** ❌ **NumberFormatException**

**Explanation:** `"abc"` cannot be converted to an integer.

---

### 🔹 **Q9. Identify the error in the code:**

```java
import java.io.*;

public class Test9 {
    public static void main(String[] args) {
        FileReader fr = new FileReader("abc.txt");
    }
}
```

**Answer:** ❌ **IOException not handled**

**Explanation:** Since `FileReader` throws `FileNotFoundException`, the code must either **handle it using `try-catch`** or **declare it using `throws`**.

---

### 🔹 **Q10. What should be used to handle or declare a checked exception like `IOException`?**

**Answer:** ✅ **Either try-catch or throws**

**Explanation:** Checked exceptions must be either caught or declared.

---

## ✅ SHORT CODING QUESTIONS WITH SOLUTIONS

---

### 🔹 **Q11. Write a Java program to demonstrate NullPointerException and handle it.**

```java
public class NullPointerDemo {
    public static void main(String[] args) {
        try {
            String s = null;
            System.out.println(s.length());
        } catch (NullPointerException e) {
            System.out.println("Caught NullPointerException: " + e.getMessage());
        }
    }
}
```

---

### 🔹 **Q12. Write a method that throws IllegalArgumentException if input is less than 1.**

```java
public class IllegalArgumentDemo {
    public static void setMarks(int marks) {
        if (marks < 1) {
            throw new IllegalArgumentException("Marks must be positive.");
        }
        System.out.println("Valid Marks: " + marks);
    }

    public static void main(String[] args) {
        setMarks(-10);
    }
}
```

---

### 🔹 **Q13. Modify the program to handle FileNotFoundException:**

```java
import java.io.*;

public class FileNotFoundDemo {
    public static void main(String[] args) {
        try {
            FileInputStream fis = new FileInputStream("sample.txt");
            System.out.println("File opened successfully");
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + e.getMessage());
        }
    }
}
```

---

### 🔹 **Q14. Java program to parse an integer from a string, handle NumberFormatException.**

```java
public class NumberFormatDemo {
    public static void main(String[] args) {
        String s = "12x";
        try {
            int n = Integer.parseInt(s);
            System.out.println("Number = " + n);
        } catch (NumberFormatException e) {
            System.out.println("Invalid number format: " + e.getMessage());
        }
    }
}
```

---

### 🔹 **Q15. Program to show ArrayIndexOutOfBoundsException and handle it.**

```java
public class ArrayIndexDemo {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30};
        try {
            System.out.println(arr[5]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Invalid index: " + e.getMessage());
        }
    }
}
```

---

Would you like me to:

* Convert this into a **printable PDF worksheet**?
* Give a **mock quiz format** with scoring?
* Create a **visual summary chart** for revision?

Let me know!
