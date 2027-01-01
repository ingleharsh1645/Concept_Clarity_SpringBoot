# Java Generics — Complete Study & Interview Guide (Hinglish + Code)

Yeh README file Java Generics ke sabhi core concepts, types, working mechanism, rules, aur interview questions ko ek jagah organize karti hai.

---

## Table of Contents
1. [Java Generics Kya Hai?](#1-java-generics-kya-hai)
2. [Generics Kaise Kaam Karta Hai (Step-by-Step)](#2-generics-kaise-kaam-karta-hai-step-by-step)
3. [Types of Generics (With Simple Examples)](#3-types-of-generics-with-simple-examples)
4. [Bounded Types & Wildcards (`extends` vs `super`)](#4-bounded-types--wildcards-extends-vs-super)
5. [Interview Questions & Answers (All Categories)](#5-interview-questions--answers-all-categories)
6. [Tricky Output / Compile-Error Code Snippet](#6-tricky-output--compile-error-code-snippet)

---

## 1. Java Generics Kya Hai?

**Java Generics** (introduced in J2SE 5.0) ek language feature hai jo classes, interfaces, aur methods ko **type-parameterized** banata hai—taaki ek hi code alag-alag reference types ke saath kaam kar sake aur **compile-time type safety** mile.

### Bina Generics vs Generics
* **Bina Generics:** `Object` use karna padta tha, jisme galat type dalne par runtime par `ClassCastException` aata tha aur baar-baar explicit type casting karni padti thi.
* **Generics ke Saath:** `<T>` jaise placeholder par concrete type (`String`, `Integer`) specify karte hain, jisse compiler pehle hi galat type rok deta hai.

### Key Benefits
* **Compile-time type safety:** Galat type program run hone se pehle hi pakda jaata hai.
* **No explicit casting:** `List<String>` se value nikalne par seedha `String` milta hai.
* **Code reusability:** Ek hi `Box<T>` class `String`, `Integer`, `Double` sabke liye chalti hai.
* **Diamond Operator (`<>`):** Java 7+ mein right-hand side par type repeat karne ki zaroorat nahi (`Box<Integer> b = new Box<>();`).

---

## 2. Generics Kaise Kaam Karta Hai (Step-by-Step)

1. **Declaration (`<T>`, `<K, V>`):** Class, interface, ya method mein type placeholder likhte hain.
2. **Compile-Time Checking:** Compiler verify karta hai ki sirf matching type hi pass ho.
3. **Type Erasure (Bytecode Generation):** Compile hone ke baad generic type information bytecode se hata di jaati hai:
   * Unbounded `<T>` ko `Object` se replace kiya jaata hai.
   * Bounded `<T extends Number>` ko `Number` se replace kiya jaata hai.
   * Jahan zaroorat ho wahan compiler automatically type cast insert karta hai.

---

## 3. Types of Generics (With Simple Examples)

Java mein generics ke **4 main forms** hote hain:

| Type | Kya Hota Hai | Syntax Pattern | Kab Use Karein |
| :--- | :--- | :--- | :--- |
| **1. Generic Class** | Poori class ek ya zyada type parameters par chalti hai | `class Box<T>` | Jab ek hi class se alag-alag types ke objects banane hon |
| **2. Generic Interface** | Interface mein type parameter hota hai | `interface Storage<T>` | Jab multiple classes ke liye ek common generic contract chahiye |
| **3. Generic Method** | Sirf ek method generic hota hai (class normal ho sakti hai) | `<T> void print(T item)` | Jab sirf ek utility/helper method ko flexible banana ho |
| **4. Wildcards (`?`)** | Unknown type ko represent karta hai | `List<?>`, `List<? extends Number>` | Jab method arguments mein flexible collections pass karni hon |

### 3.1 Generic Class (`Box<T>`)
```java
class Box<T> {
    private T item;

    public void set(T item) {
        this.item = item;
    }

    public T get() {
        return item;
    }
}

public class GenericClassDemo {
    public static void main(String[] args) {
        Box<String> nameBox = new Box<>();
        nameBox.set("Rahul");
        String name = nameBox.get();

        Box<Integer> ageBox = new Box<>();
        ageBox.set(22);
        Integer age = ageBox.get();
    }
}
```

### 3.2 Generic Interface (`Storage<T>`)
```java
interface Storage<T> {
    void add(T item);
}

class NameStorage implements Storage<String> {
    @Override
    public void add(String name) {
        System.out.println("Saved name: " + name);
    }
}

class MarksStorage implements Storage<Integer> {
    @Override
    public void add(Integer marks) {
        System.out.println("Saved marks: " + marks);
    }
}
```

### 3.3 Generic Method
```java
class Printer {
    public <T> void printItem(T item) {
        System.out.println(item);
    }
}

public class GenericMethodDemo {
    public static void main(String[] args) {
        Printer p = new Printer();
        p.printItem("Hello");
        p.printItem(100);
        p.printItem(99.5);
    }
}
```

### 3.4 Wildcard (`?`)
```java
import java.util.List;

class WildcardDemo {
    public static void showList(List<?> list) {
        for (Object item : list) {
            System.out.println(item);
        }
    }

    public static void main(String[] args) {
        showList(List.of("Amit", "Neha"));
        showList(List.of(10, 20));
    }
}
```

---

## 4. Bounded Types & Wildcards (`extends` vs `super`)

### 4.1 `Integer` ya `String` ko `extends` kyun nahi karte?
* `String` aur `Integer` dono `final` classes hain (inki subclass nahi ban sakti).
* Isliye `<T extends ...>` mein hamesha **parent class** (jaise `Number`) ya **interface** (jaise `Comparable<T>`, `CharSequence`) rakhte hain.

```java
class NumberBox<T extends Number> {
    private T num;
}

public static <T extends Comparable<T>> T findMax(T a, T b) {
    return a.compareTo(b) > 0 ? a : b;
}
```

### 4.2 Upper Bounded Wildcard (`List<? extends Number>`)
* `List<Number>` parameter mein `List<Integer>` pass nahi ho sakta kyunki generics **invariant** hote hain.
* `List<? extends Number>` ka matlab hai: **Number family (`Integer`, `Double`, `Float`) ki koi bhi list allow karo.**
* **Rule:** Isse values **read** kar sakte hain, lekin naya element `add()` nahi kar sakte (sirf `null` allowed hai).

```java
import java.util.List;

public class UpperBoundDemo {
    public static void printSum(List<? extends Number> list) {
        double sum = 0;
        for (Number n : list) {
            sum += n.doubleValue();
        }
        System.out.println("Total: " + sum);
    }

    public static void main(String[] args) {
        printSum(List.of(10, 20, 30));
        printSum(List.of(12.5, 7.5));
    }
}
```

### 4.3 PECS Rule (Producer Extends, Consumer Super)
* **Producer (`<? extends T>`):** Jab collection se data **read / produce** karna ho.
* **Consumer (`<? super T>`):** Jab collection mein data **write / add / consume** karna ho (jaise `List<? super Integer>` mein `Integer` add karna).

---

## 5. Interview Questions & Answers (All Categories)

### Category A: Basic & Core Concepts
1. **Generics kya hain aur kyun use karte hain?**
   * Type-parameterized code likhne ke liye jo compile-time type safety deta hai, explicit casting hatata hai, aur code reuse badhata hai.
2. **Raw type kya hota hai aur ise kyun avoid karein?**
   * Bina type argument ke generic type likhna (`List list = new ArrayList();`). Yeh compile-time checks bypass karta hai aur runtime par `ClassCastException` ka risk laata hai.
3. **Diamond Operator (`<>`) kya hai?**
   * Java 7 ka feature jisse constructor call mein type arguments repeat nahi karne padte (`new ArrayList<>()`).
4. **Standard Type Parameter Naming Conventions kya hain?**
   * `T` (Type), `E` (Element), `K` (Key), `V` (Value), `N` (Number), `S, U, V` (additional types).

### Category B: Type Erasure & Internals
5. **Type Erasure kya hai?**
   * Compile time ke baad generic type information bytecode se remove karne ka process. Unbounded `<T>` `Object` ban jaata hai aur bounded `<T extends Number>` `Number` ban jaata hai.
6. **Bridge Method kya hota hai?**
   * Jab koi subclass generic class/interface ke method ko override karti hai, to type erasure ke baad polymorphism maintain rakhne ke liye compiler synthetic bridge method generate karta hai.
7. **`List<String>` aur `List<Integer>` ka runtime class kya hota hai?**
   * Dono ka runtime class `java.util.ArrayList` hota hai (`list1.getClass() == list2.getClass()` returns `true`).

### Category C: Wildcards & Bounds
8. **Bounded Type Parameters kya hote hain?**
   * Type parameter par upper bound lagana (`<T extends Number>`). Multiple bounds ke liye `&` use hota hai (`<T extends Number & Comparable<T>>`), jisme class hamesha pehle aati hai.
9. **`<?>`, `<? extends T>`, aur `<? super T>` mein kya fark hai?**
   * `<?>` (unbounded—any type), `<? extends T>` (upper bounded—`T` ya subtype, read-only), `<? super T>` (lower bounded—`T` ya supertype, write/add allowed).
10. **PECS Rule kya hai?**
    * **P**roducer **E**xtends (`? extends T` for reading), **C**onsumer **S**uper (`? super T` for writing/adding).
11. **`<T>` aur `<?>` mein kya fark hai?**
    * `<T>` ko method/class ke andar return type ya multiple parameters mein reuse kar sakte hain; `<?>` ek anonymous single-use wildcard hai.

### Category D: Tricky & "Why Not Allowed?" Questions

| Question | Interview Explanation |
| :--- | :--- |
| **Primitive types (`int`, `double`) kyun nahi chalte?** | Type erasure ke baad sab `Object` mein badalta hai, aur primitives `Object` nahi hote—isliye wrapper classes (`Integer`, `Double`) use hoti hain. |
| **Kya `List<Integer>`, `List<Object>` ka subtype hai?** | **Nahi** (Generics **invariant** hain). Warna `List<Object>` reference ke through `List<Integer>` mein `String` insert ho jaata. |
| **Generics vs Arrays mein kya fark hai?** | Arrays **covariant** aur **reifiable** (runtime type preserved) hote hain; Generics **invariant** aur **erased** hote hain. |
| **`new T()` ya `new T[]` kyun allowed nahi hai?** | Type erasure ke baad runtime par JVM ko `T` ka exact class/constructor nahi pata hota. |
| **Static field mein class ka `<T>` kyun use nahi kar sakte?** | Ek generic class ke sabhi instances (`Box<String>`, `Box<Integer>`) ek hi `static` variable share karte hain. (Par `static <T> void m(T x)` allowed hai). |
| **`instanceof List<String>` kyun error deta hai?** | Runtime par `<String>` erase ho chuka hota hai; sirf `instanceof List<?>` allowed hai. |
| **`void m(List<String>)` aur `void m(List<Integer>)` overload kyun nahi ho sakte?** | Type erasure ke baad dono ka signature `void m(List)` ban jaata hai (duplicate method signature error). |
| **Generic Exception class (`class MyEx<T> extends Exception`) kyun allowed nahi?** | Runtime par `catch` block `MyEx<String>` aur `MyEx<Integer>` mein fark nahi kar sakta kyunki type info erase ho chuki hoti hai. |

---

## 6. Tricky Output / Compile-Error Code Snippet

```java
import java.util.ArrayList;
import java.util.List;

public class GenericsInterviewSnippet {
    public static void main(String[] args) {
        List<? extends Number> list1 = new ArrayList<Integer>();
        Number n = list1.get(0);   // Allowed: reading as Number
        // list1.add(10);          // Compile Error: cannot add to ? extends Number
        list1.add(null);           // Allowed: only null can be added

        List<? super Integer> list2 = new ArrayList<Number>();
        list2.add(10);             // Allowed: Integer or its subtype can be added
        Object obj = list2.get(0); // Allowed: read only as Object
    }
}
```

