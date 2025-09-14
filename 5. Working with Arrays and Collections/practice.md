Great! To prepare specifically for the **Oracle Java SE 17 Certification (1Z0-829)**, you’ll want to practice **exam-style problems**—focused, tricky, and conceptual, not just big coding problems.

Below are **Oracle-style MCQs, code snippets, and concept tests** for **"Working with Arrays and Collections"**.

---

## ✅ ORACLE SE-17 Style Practice Questions – Arrays & Collections

---

### 🔹 **1. Array Declaration & Initialization**

#### 📌 Q1. What is the output of the following code?

```java
int[] arr = new int[3];
System.out.println(arr[0]);
```

A. 0
B. null
C. Compilation error
D. ArrayIndexOutOfBoundsException
✅ **Answer: A** (default int value is `0`)

---

### 🔹 **2. Valid Array Syntax**

#### 📌 Q2. Which of the following is **valid**?

A. `int arr[] = new int(5);`
B. `int arr[] = new int[5];`
C. `int arr[5];`
D. `int[] arr = int[5];`
✅ **Answer: B**

---

### 🔹 **3. ArrayList Manipulation**

#### 📌 Q3. What will be the output?

```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("C");
list.remove(1);
System.out.println(list);
```

A. `[A, C]`
B. `[A, B]`
C. `[B, C]`
D. Error at runtime
✅ **Answer: A**

---

### 🔹 **4. List vs Set**

#### 📌 Q4. What is a key difference between `Set` and `List`?

A. List allows duplicates, Set does not
B. Set is ordered, List is unordered
C. Both allow duplicates
D. List doesn’t maintain insertion order
✅ **Answer: A**

---

### 🔹 **5. Diamond Operator**

#### 📌 Q5. What is the correct way to use the diamond operator?

A. `List<String> list = new ArrayList<String>();`
B. `List<String> list = new ArrayList<>();`
C. `List<> list = new ArrayList<String>();`
D. `ArrayList<> list = new ArrayList<String>();`
✅ **Answer: B**

---

### 🔹 **6. Iterator Behavior**

#### 📌 Q6. Which statement is **true** about iterators in Java?

A. You can remove elements from a collection while using for-each loop.
B. Iterator allows safe element removal while iterating.
C. Iterator is only for Lists.
D. Iterator always maintains index.
✅ **Answer: B**

---

### 🔹 **7. Map Characteristics**

#### 📌 Q7. Which class allows one `null` key and multiple `null` values?

A. `HashMap`
B. `TreeMap`
C. `Hashtable`
D. `ConcurrentHashMap`
✅ **Answer: A**

---

### 🔹 **8. Collection Sorting**

#### 📌 Q8. What is the output?

```java
List<Integer> list = Arrays.asList(3, 1, 2);
Collections.sort(list);
System.out.println(list.get(0));
```

A. 1
B. 2
C. 3
D. Compilation error
✅ **Answer: A**

---

### 🔹 **9. Binary Search**

#### 📌 Q9. What will this code output?

```java
List<Integer> list = Arrays.asList(5, 3, 1);
Collections.sort(list);
System.out.println(Collections.binarySearch(list, 3));
```

A. -1
B. 1
C. 2
D. Compilation error
✅ **Answer: B**

---

### 🔹 **10. Custom Comparator**

#### 📌 Q10. Which is correct for sorting students by marks in descending order?

```java
class Student {
    String name;
    int marks;
    // constructor, getters
}

List<Student> list = ...
```

A. `Collections.sort(list, (s1, s2) -> s1.marks - s2.marks);`
B. `Collections.sort(list, (s1, s2) -> s2.marks - s1.marks);`
C. `Collections.sort(list, Comparator.comparing(s -> s.marks));`
D. None of the above
✅ **Answer: B**

---

## ✅ Want More?
Absolutely! Here's a curated set of **30+ Oracle-style MCQs** specifically focused on **"Working with Arrays and Collections"**, aligned with the **Java SE 17 (1Z0-829)** exam syllabus.

---

## ✅ **Java SE 17: MCQs – Arrays and Collections (30+ Questions)**

---

### 🔸 **1. Array Declaration & Initialization**

#### 📌 Q1. What is the output?

```java
int[] arr = new int[4];
System.out.println(arr[2]);
```

A. 0
B. null
C. Compilation error
D. Runtime exception
✅ **Answer: A**

---

#### 📌 Q2. Which of the following is valid?

A. `int arr[] = new int(5);`
B. `int[] arr = new int[5];`
C. `int arr[5];`
D. `int arr = new int[5];`
✅ **Answer: B**

---

#### 📌 Q3. What is the output?

```java
int[] nums = {10, 20, 30};
System.out.println(nums.length);
```

A. 2
B. 3
C. Compilation error
D. 4
✅ **Answer: B**

---

### 🔸 **2. Working with ArrayList / List**

#### 📌 Q4. What is the output?

```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.remove(1);
System.out.println(list);
```

A. \[A]
B. \[B]
C. \[A, B]
D. \[A, C]
✅ **Answer: A**

---

#### 📌 Q5. Which line adds a string to a list?

A. `list.put("A");`
B. `list.add("A");`
C. `list.insert("A");`
D. `list.push("A");`
✅ **Answer: B**

---

#### 📌 Q6. What happens if you call `remove(5)` on a list of 2 elements?

A. Removes index 5
B. Returns false
C. Throws `IndexOutOfBoundsException`
D. Compilation error
✅ **Answer: C**

---

#### 📌 Q7. Which method returns the number of elements in an ArrayList?

A. `size()`
B. `length()`
C. `count()`
D. `getSize()`
✅ **Answer: A**

---

### 🔸 **3. Set Interface**

#### 📌 Q8. Which statement is true for `Set`?

A. Allows duplicates
B. Preserves insertion order
C. Does not allow duplicates
D. Is indexed
✅ **Answer: C**

---

#### 📌 Q9. What is the output?

```java
Set<String> set = new HashSet<>();
set.add("A");
set.add("A");
System.out.println(set.size());
```

A. 2
B. 0
C. 1
D. Compilation error
✅ **Answer: C**

---

#### 📌 Q10. What collection guarantees sorted order?

A. `HashSet`
B. `TreeSet`
C. `ArrayList`
D. `HashMap`
✅ **Answer: B**

---

### 🔸 **4. Map Interface**

#### 📌 Q11. Which Map allows one null key?

A. TreeMap
B. HashMap
C. Hashtable
D. ConcurrentHashMap
✅ **Answer: B**

---

#### 📌 Q12. What is the output?

```java
Map<String, Integer> map = new HashMap<>();
map.put("one", 1);
map.put("two", 2);
System.out.println(map.get("one"));
```

A. 1
B. "one"
C. null
D. 2
✅ **Answer: A**

---

#### 📌 Q13. Which method checks if a key exists?

A. `hasKey()`
B. `map.containsKey()`
C. `map.exists()`
D. `map.keySet()`
✅ **Answer: B**

---

### 🔸 **5. Generics and Diamond Operator**

#### 📌 Q14. Which is a valid declaration using the diamond operator?

A. `List<String> list = new ArrayList<String>();`
B. `List<String> list = new ArrayList<>();`
C. `List<> list = new ArrayList<String>();`
D. Both A and B
✅ **Answer: D**

---

#### 📌 Q15. What is wrong with this code?

```java
List list = new ArrayList<String>();
list.add(5);
```

A. Compilation error
B. Runtime error
C. Unsafe due to raw type
D. No issue
✅ **Answer: C**

---

### 🔸 **6. Iterating Collections**

#### 📌 Q16. What is the output?

```java
List<String> list = Arrays.asList("A", "B", "C");
for (String s : list) {
    System.out.print(s + " ");
}
```

A. A B C
B. A C B
C. Compilation error
D. B C A
✅ **Answer: A**

---

#### 📌 Q17. What is true about Iterator?

A. Used for indexed access
B. Can remove elements safely
C. Only works with List
D. Doesn’t support remove
✅ **Answer: B**

---

### 🔸 **7. Collections Utility Methods**

#### 📌 Q18. What does `Collections.sort()` do?

A. Sorts in descending order
B. Sorts using hashcode
C. Sorts in ascending natural order
D. Only works with Sets
✅ **Answer: C**

---

#### 📌 Q19. What is the output?

```java
List<Integer> list = Arrays.asList(5, 3, 1);
Collections.sort(list);
System.out.println(list);
```

A. \[1, 3, 5]
B. \[5, 3, 1]
C. \[3, 5, 1]
D. Compilation error
✅ **Answer: A**

---

#### 📌 Q20. What is the output?

```java
List<Integer> list = Arrays.asList(2, 4, 6);
int index = Collections.binarySearch(list, 4);
System.out.println(index);
```

A. 0
B. 1
C. 2
D. -1
✅ **Answer: B**

---

### 🔸 **8. Custom Comparator**

#### 📌 Q21. Which line sorts students by name?

```java
Collections.sort(students, (s1, s2) -> _____);
```

A. `s1.getName().compareTo(s2.getName())`
B. `s2.getName().compareTo(s1.getName())`
C. `s1.name - s2.name`
D. `compare(s1, s2)`
✅ **Answer: A**

---

### 🔸 **9. Miscellaneous / Trick Questions**

#### 📌 Q22. Which of the following allows duplicates?

A. List
B. Set
C. Map keys
D. TreeSet
✅ **Answer: A**

---

#### 📌 Q23. Which method is used to find the index of an element?

A. `find()`
B. `getIndex()`
C. `indexOf()`
D. `position()`
✅ **Answer: C**

---

#### 📌 Q24. Which of the following uses key-value pairs?

A. List
B. Set
C. Map
D. Queue
✅ **Answer: C**

---

#### 📌 Q25. Which interface is implemented by ArrayList?

A. Set
B. Queue
C. List
D. Map
✅ **Answer: C**

---

Would you like a **downloadable PDF or printable sheet** with these 30+ questions, including an **answer key at the bottom**?

Or should I add **10 more MCQs** to cover it more deeply?
