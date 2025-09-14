Sure Ajith! Here's a structured and **easy-to-follow guide** to master **Controlling Program Flow in Java**, including:

---

## ✅ **1. Conditional Statements**

### 🔹 `if`, `else if`, `else`

```java
int age = 18;

if (age < 18) {
    System.out.println("Minor"); 
} else if (age == 18) {
    System.out.println("Just turned adult");
} else {
    System.out.println("Adult");
}
```

### 🔹 `ternary` operator (short form of if-else)

```java
int age = 20;
String result = (age >= 18) ? "Adult" : "Minor";
System.out.println(result);
```

---

## ✅ **2. Loops**

### 🔹 `for` loop

```java
for (int i = 1; i <= 5; i++) {
    System.out.println("Hello " + i);
}
```

### 🔹 `while` loop

```java
int i = 1;
while (i <= 5) {
    System.out.println("Hi " + i);
    i++;
}
```

### 🔹 `do-while` loop

```java
int i = 1;
do {
    System.out.println("Hey " + i);
    i++;
} while (i <= 5);
```

### 🔹 `for-each` loop (used with arrays or collections)

```java
int[] nums = {10, 20, 30};
for (int num : nums) {
    System.out.println(num);
}
```

---

## ✅ **3. Break and Continue**

### 🔹 `break`: exits the loop

```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) break;
    System.out.println(i);
}
```

### 🔹 `continue`: skips current iteration

```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue;
    System.out.println(i);
}
```

---

## ✅ **4. `switch` and `switch` Expressions**

### 🔹 Traditional `switch`

```java
int day = 2;
switch (day) {
    case 1: System.out.println("Monday"); break;
    case 2: System.out.println("Tuesday"); break;
    default: System.out.println("Other day");
}
```

### 🔹 `switch` expression (Java 14+)

```java
int day = 2;
String result = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    default -> "Other day";
};
System.out.println(result);
```

### 🔹 `switch` with `yield` (for complex logic)

```java
int day = 2;
String result = switch (day) {
    case 1 -> "Monday";
    case 2 -> {
        System.out.println("Executing block...");
        yield "Tuesday";
    }
    default -> "Other day";
};
System.out.println(result);
```

---

## 🎯 Practice Ideas

Absolutely, Ajith! Here's the **complete set of MCQs** on **Controlling Program Flow in Java**, with **answers and explanations** for each question.

---

## ✅ **Section 1: `if`, `else`, `ternary`**

---

### **Q1. What is the output?**

```java
int x = 10;
if (x > 10)
    System.out.println("A");
else if (x >= 10)
    System.out.println("B");
else
    System.out.println("C");
```

**Answer: B**

**Explanation:**

* `x > 10` is false.
* `x >= 10` is true, so "B" is printed.

---

### **Q2. Which is a correct ternary usage?**

**A.** `int result = (x > y) ? x : y;`
**B.** `int result = x > y ? x;`
**C.** `int result = ? x > y : x : y;`
**D.** `int result = (x > y) : x ? y;`

**Answer: A**

**Explanation:**
The correct ternary syntax is:
`condition ? valueIfTrue : valueIfFalse`.

---

## ✅ **Section 2: Loops**

---

### **Q3. Output of this loop?**

```java
int i = 0;
do {
    System.out.println(i);
    i++;
} while (i < 3);
```

**Answer: A. 0 1 2**

**Explanation:**
`do-while` loop executes at least once.
Loop runs while `i < 3`. Values printed: `0, 1, 2`.

---

### **Q4. Valid enhanced for-loop syntax?**

**A.** `for (int i = 0; i < arr.length; i++)`
**B.** `for (int i : arr)`
**C.** `for (i : arr)`
**D.** `for (int i : int[] arr)`

**Answer: B**

**Explanation:**

* `B` is correct enhanced `for-each` loop.
* `A` is a regular `for` loop.
* `C` and `D` are invalid syntax.

---

### **Q5. How many times will loop run?**

```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) break;
    System.out.println(i);
}
```

**Answer: D. 2**

**Explanation:**

* Prints `1` and `2`.
* At `i == 3`, `break` stops the loop.

---

## ✅ **Section 3: break and continue**

---

### **Q6. What is the output?**

```java
for (int i = 0; i < 5; i++) {
    if (i == 2) continue;
    System.out.print(i + " ");
}
```

**Answer: B. 0 1 3 4**

**Explanation:**

* When `i == 2`, `continue` skips the print.
* All others are printed.

---

### **Q7. Which is true?**

**A.** `break` skips the current iteration
**B.** `continue` exits the loop
**C.** `break` exits the loop
**D.** `continue` exits the program

**Answer: C**

**Explanation:**

* `break` exits the loop completely.
* `continue` just skips the current iteration.

---

## ✅ **Section 4: switch & yield**

---

### **Q8. Output of this code?**

```java
int day = 2;
String name = switch (day) {
    case 1 -> "Sunday";
    case 2 -> "Monday";
    default -> "Unknown";
};
System.out.println(name);
```

**Answer: B. Monday**

**Explanation:**

* Case 2 matches → "Monday" returned directly.

---

### **Q9. What is true about `yield`?**

**A.** `yield` is used only in loops
**B.** `yield` returns a value from a block in switch expressions
**C.** `yield` replaces return inside switch methods
**D.** `yield` is optional in switch expressions

**Answer: B**

**Explanation:**

* In a **block inside a `switch` expression**, `yield` is used to return a value.

---

### **Q10. What will this print?**

```java
int val = 2;
String msg = switch (val) {
    case 1 -> "One";
    case 2 -> {
        System.out.println("Inside case 2");
        yield "Two";
    }
    default -> "Other";
};
System.out.println(msg);
```

**Answer: B. Inside case 2 Two**

**Explanation:**

* Case 2 matches.
* `"Inside case 2"` is printed from the block.
* `yield "Two"` returns the value assigned to `msg`.
* So output is:

  ```
  Inside case 2
  Two
  ```

---

## ✅ Summary Table

| Question | Answer | Key Concept                              |
| -------- | ------ | ---------------------------------------- |
| Q1       | B      | if-else chain                            |
| Q2       | A      | ternary operator syntax                  |
| Q3       | A      | do-while loop executes at least once     |
| Q4       | B      | enhanced for-loop syntax                 |
| Q5       | D      | break statement inside loop              |
| Q6       | B      | continue skips iteration                 |
| Q7       | C      | break exits the loop                     |
| Q8       | B      | switch expression with arrow syntax      |
| Q9       | B      | yield returns value in switch expression |
| Q10      | B      | switch with block + yield                |

---

Would you like more **advanced questions** or a **coding exercise** on this topic next?

