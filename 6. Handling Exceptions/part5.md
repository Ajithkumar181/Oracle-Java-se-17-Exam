Great! Mastering **try-with-resources** with **AutoCloseable** is an important topic for the Oracle Java SE 17 exam and a key skill for writing clean, safe Java code that manages resources well.

Let me explain it simply, step-by-step, with examples and tips tailored for your exam prep.

---

## 1. What is try-with-resources?

The **try-with-resources** statement was introduced in Java 7 to simplify resource management.

**Resources** are things like files, database connections, sockets, etc., that must be closed after use to avoid resource leaks.

Instead of manually closing resources in a finally block, try-with-resources automatically closes all resources declared in the try parentheses at the end of the block.

---

## 2. What is AutoCloseable?

Any object that implements the `AutoCloseable` interface can be used as a resource in try-with-resources.

The interface looks like this:

```java
public interface AutoCloseable {
    void close() throws Exception;
}
```

Java's standard classes like `InputStream`, `OutputStream`, `Connection` (JDBC), `Scanner`, etc., implement AutoCloseable.

---

## 3. Basic syntax of try-with-resources

```java
try (ResourceType resource = new ResourceType()) {
    // use resource here
} catch (Exception e) {
    // handle exception
}
// resource.close() is called automatically here, even if exceptions occur
```

---

## 4. Why use try-with-resources?

* It **automatically closes** resources, avoiding leaks.
* Cleaner and shorter code compared to try-finally.
* Works even if an exception is thrown.
* Supports multiple resources in one statement.

---

## 5. Example: Reading a file with try-with-resources

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class FileReadExample {
    public static void main(String[] args) {
        try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
            String line;
            while ((line = br.readLine()) != null) {
                System.out.println(line);
            }
        } catch(IOException e) {
            e.printStackTrace();
        }
    }
}
```

No need to call `br.close()`, it’s automatic.

---

## 6. Example: Using multiple resources

```java
try (
    BufferedReader br = new BufferedReader(new FileReader("input.txt"));
    BufferedWriter bw = new BufferedWriter(new FileWriter("output.txt"))
) {
    String line;
    while ((line = br.readLine()) != null) {
        bw.write(line);
        bw.newLine();
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

Both `br` and `bw` will be closed automatically in reverse order.

---

## 7. Custom AutoCloseable class example

You can create your own resource class that implements AutoCloseable:

```java
class MyResource implements AutoCloseable {
    public MyResource() {
        System.out.println("Resource opened");
    }
    
    public void doSomething() {
        System.out.println("Using resource");
    }
    
    @Override
    public void close() {
        System.out.println("Resource closed");
    }
}

public class TestResource {
    public static void main(String[] args) {
        try (MyResource r = new MyResource()) {
            r.doSomething();
        }
    }
}
```

Output:

```
Resource opened
Using resource
Resource closed
```

---

## 8. Important exam notes:

* Resources declared **must implement AutoCloseable** (or Closeable).
* Resources are closed **in reverse order** of their declaration.
* `close()` is called **automatically at the end of the try block**, regardless of exceptions.
* If exceptions occur in both the try block and in `close()`, the exception from `close()` is **suppressed** and can be retrieved with `Throwable.getSuppressed()`.
* You can declare **final or effectively final** variables outside try block and use them as resources inside try with this syntax (Java 9+):

```java
MyResource r = new MyResource();
try (r) {
   r.doSomething();
}
```

---

## 9. Common pitfalls to avoid

* Don't try to use resources that **don't implement AutoCloseable** inside try-with-resources.
* Don't forget that if you manually close inside try block, you might cause errors.
* Beware of exceptions in `close()`. They are suppressed but not lost.

---

## 10. Practice questions for exam prep

1. Which interface must a class implement to be used in try-with-resources?
2. How many resources can you declare in try-with-resources?
3. What happens if an exception occurs both in try block and in `close()`?
4. Can you use variables declared outside the try block as resources inside try-with-resources? (Java 9+)
5. Write a custom class implementing AutoCloseable and use it in try-with-resources.

---

Sure! Here are the **Oracle Java SE 17 exam-style questions** on **try-with-resources and AutoCloseable**, with answers and explanations. This format will help you get ready for the exam pattern.

---

# Oracle Java SE 17 Practice Questions with Answers

---

### Question 1

**Which interface must a class implement to be used as a resource in a try-with-resources statement?**

A) Serializable
B) AutoCloseable
C) Closeable
D) Runnable

**Answer:** B) AutoCloseable

**Explanation:**
The try-with-resources statement requires the resource to implement `AutoCloseable` (or `Closeable`, which extends `AutoCloseable`) so the resource can be automatically closed.

---

### Question 2

**What is the order of resource closure for the following code?**

```java
try (ResourceA a = new ResourceA(); ResourceB b = new ResourceB()) {
    // use resources
}
```

A) `a.close()` then `b.close()`
B) `b.close()` then `a.close()`
C) Only `a.close()`
D) Only `b.close()`

**Answer:** B) `b.close()` then `a.close()`

**Explanation:**
Resources are closed in **reverse order** of their declaration.

---

### Question 3

**What is the output of this code?**

```java
class TestResource implements AutoCloseable {
    public TestResource() { System.out.println("Resource created"); }
    public void close() { System.out.println("Resource closed"); }
    public void use() { System.out.println("Resource used"); }
}

public class Main {
    public static void main(String[] args) {
        try (TestResource r = new TestResource()) {
            r.use();
        }
    }
}
```

**Answer:**

```
Resource created  
Resource used  
Resource closed
```

**Explanation:**

* Constructor prints "Resource created" when the resource is created.
* Inside try block, `use()` prints "Resource used".
* At end of try block, `close()` is automatically called printing "Resource closed".

---

### Question 4

**If an exception is thrown inside the try block and another exception is thrown inside the `close()` method, which exception is propagated? How can you access the suppressed exception?**

**Answer:**
The **exception thrown inside the try block** is propagated (primary exception). The exception thrown by the `close()` method is **suppressed** and attached to the primary exception.

You can access suppressed exceptions using the `getSuppressed()` method on the primary exception, e.g.:

```java
try {
    // try-with-resources block
} catch (Exception e) {
    for (Throwable t : e.getSuppressed()) {
        System.out.println("Suppressed: " + t);
    }
}
```

---

### Question 5

**Which of the following can be used inside try-with-resources?**

A) `InputStream`
B) A class that implements `AutoCloseable`
C) A class that implements `Runnable`
D) An integer primitive type variable

**Answer:** A) and B)

**Explanation:**
Only resources that implement `AutoCloseable` (like `InputStream`) can be used. `Runnable` and primitives cannot.

---

### Question 6

**Does the following code compile and what is its output?**

```java
class MyResource implements AutoCloseable {
    public void close() { System.out.println("Closed"); }
    public void work() { System.out.println("Working"); }
}

public class Main {
    public static void main(String[] args) {
        MyResource r = new MyResource();
        try (r) {
            r.work();
        }
    }
}
```

**Answer:**
Yes, it compiles and runs (Java 9+ feature). Output:

```
Working  
Closed
```

**Explanation:**
Java 9 introduced the ability to use effectively final or final variables as resources in try-with-resources by writing `try (r)` without re-declaring the variable.

---

### Question 7

**Write a simple class named `MyFile` that implements `AutoCloseable` and use it in a try-with-resources block.**

**Answer:**

```java
class MyFile implements AutoCloseable {
    public MyFile() {
        System.out.println("Opening file");
    }
    public void work() {
        System.out.println("Working with file");
    }
    @Override
    public void close() {
        System.out.println("Closing file");
    }
}

public class Main {
    public static void main(String[] args) {
        try (MyFile file = new MyFile()) {
            file.work();
        }
    }
}
```

Output:

```
Opening file  
Working with file  
Closing file
```

---

### Question 8

**Identify the problem in this code:**

```java
try (int num = 5) {
    System.out.println(num);
}
```

**Answer:**
Compilation error: `int` is a primitive type and **cannot be used as a resource** in try-with-resources. Only variables of types that implement `AutoCloseable` are allowed.

---

### Question 9

**Write code to catch the primary exception in a try-with-resources and retrieve any suppressed exceptions.**

**Answer:**

```java
class MyResource implements AutoCloseable {
    public void close() throws Exception {
        throw new Exception("Exception in close");
    }
    public void doWork() throws Exception {
        throw new Exception("Exception in work");
    }
}

public class Main {
    public static void main(String[] args) {
        try (MyResource r = new MyResource()) {
            r.doWork();
        } catch (Exception e) {
            System.out.println("Caught: " + e.getMessage());
            for (Throwable suppressed : e.getSuppressed()) {
                System.out.println("Suppressed: " + suppressed.getMessage());
            }
        }
    }
}
```

Output:

```
Caught: Exception in work  
Suppressed: Exception in close
```

---

### Question 10

**Which are benefits of try-with-resources over try-finally?**

A) Automatic resource closure
B) Cleaner and more readable code
C) Only works for files
D) Supports multiple resources in one try

**Answer:** A), B), D)

**Explanation:**
Try-with-resources automatically closes all resources, cleans up code, and supports multiple resources. It is not limited to files.

---

---

If you want, I can prepare more questions or deeper explanations for any of these. Just let me know!

