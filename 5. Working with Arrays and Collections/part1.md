Here’s a **clear and beginner-friendly guide** to help you master **"Working with Arrays and Collections"** for **Oracle Java SE 17 certification** (suitable for OCP/1Z0-829).

---

## ✅ 5. Working with Arrays and Collections

---

### 📌 1. **Declare, Instantiate, and Use Arrays**

#### ➤ Syntax:

```java
int[] numbers = new int[5]; // Declaration + instantiation
numbers[0] = 10;            // Assigning values
```

#### ➤ Shortcut:

```java
String[] fruits = {"Apple", "Banana", "Mango"};
```

#### ➤ Looping:

```java
for (int i = 0; i < fruits.length; i++) {
    System.out.println(fruits[i]);
}
```

#### ➤ Enhanced For Loop:

```java
for (String fruit : fruits) {
    System.out.println(fruit);
}
```

---

### 📌 2. **Use ArrayList, List, Set, Map**

#### ➤ ArrayList (Dynamic array)

```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
System.out.println(list.get(0)); // A
```

#### ➤ Set (No duplicates)

```java
Set<String> set = new HashSet<>();
set.add("A");
set.add("A");
System.out.println(set.size()); // 1
```

#### ➤ Map (Key-value pair)

```java
Map<String, Integer> map = new HashMap<>();
map.put("Ajith", 100);
System.out.println(map.get("Ajith")); // 100
```

---

### 📌 3. **Use Diamond Operator and Generics**

#### ➤ Diamond Operator:

```java
List<String> list = new ArrayList<>(); // type inferred
```

#### ➤ Custom Generic Class:

```java
class Box<T> {
    T value;
    void set(T val) { value = val; }
    T get() { return value; }
}
Box<Integer> box = new Box<>();
box.set(5);
```

---

### 📌 4. **Iterate through Collections using Loops and Iterators**

#### ➤ For-each Loop:

```java
for (String item : list) {
    System.out.println(item);
}
```

#### ➤ Using Iterator:

```java
Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

---

### 📌 5. **Collection Sorting, Searching, and Manipulation**

#### ➤ Sorting with Collections:

```java
Collections.sort(list); // Ascending
Collections.reverse(list); // Descending
```

#### ➤ Searching:

```java
int index = Collections.binarySearch(list, "B");
```

#### ➤ Manipulations:

```java
Collections.shuffle(list);
Collections.swap(list, 0, 1);
```

---

## ✅ Quick Tips:

| Concept          | Tip                                        |
| ---------------- | ------------------------------------------ |
| Arrays           | Fixed size                                 |
| ArrayList        | Use when order matters and resizing needed |
| Set              | No duplicates                              |
| Map              | Key-value access                           |
| Generics         | Type safety                                |
| Diamond Operator | Less verbose `<>()`                        |
| Iterator         | Use when modifying while looping           |

---

## 🧠 Simple Example to Tie All Together

```java
import java.util.*;

public class CollectionsDemo {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        names.add("Alice");
        names.add("Bob");

        Set<Integer> uniqueNumbers = new HashSet<>();
        uniqueNumbers.add(10);
        uniqueNumbers.add(10); // ignored

        Map<String, Integer> scores = new HashMap<>();
        scores.put("Math", 90);

        for (String name : names) {
            System.out.println("Name: " + name);
        }

        Iterator<Integer> it = uniqueNumbers.iterator();
        while (it.hasNext()) {
            System.out.println("Unique: " + it.next());
        }

        System.out.println("Math Score: " + scores.get("Math"));
    }
}
```

---

Would you like a **PDF version** of this note or **coding exercises** to practice each concept?
