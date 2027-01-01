# 📦 Java `Optional<T>` — Complete Study & Interview Guide (Hinglish + Code)

Yeh README file Java 8 ke `Optional<T>` class ke core concepts, gift-box analogy, important methods, best practices, aur top interview questions ko ek jagah organize karti hai.

---

## 📋 Table of Contents
- [Optional Kya Hai Aur Kyu Use Hota Hai?](#-optional-kya-hai-aur-kyu-use-hota-hai)
- [Core Methods Cheat Sheet](#-core-methods-cheat-sheet)
- [Quick Code Example](#-quick-code-example)
- [Top Java Optional Interview Questions & Answers](#-top-java-optional-interview-questions--answers)

---

## 🤔 Optional Kya Hai Aur Kyu Use Hota Hai?

`Optional<T>` Java 8 (`java.util` package) mein introduce ki gayi ek container class hai. Iska mukhya uddeshya **`NullPointerException` (NPE)** ko rokna aur clean, readable, aur functional code likhna hai.

> **🎁 Gift Box Analogy:** Sochiye ki `Optional` ek **Gift Box** hai. Jab koi method kisi ko box deta hai, toh us box ke andar gift (`value`) ho bhi sakta hai aur box khali (`empty`) bhi ho sakta hai.

Pehle ke Java code mein humein har object ke liye baar-baar `if (obj != null)` checks lagane padte the. Ek bhi check miss hone par runtime par `NullPointerException` aa jata tha. `Optional` is samasya ko hal karta hai:

* **Explicit Null Handling:** Compile-time par hi developer ko alert karta hai ki value missing ho sakti hai.
* **Clean & Readable Code:** `map()`, `filter()`, aur `orElse()` ko chain karke nested `if-else` blocks se chhutkara milta hai.
* **Better API Design:** Method ka return type `Optional<User>` dekh kar hi samajh aa jata hai ki user database mein nahi bhi mil sakta.

---

## 🛠️ Core Methods Cheat Sheet

| Method | Kaam (Purpose) | Agar value `null` ho toh kya hoga? |
| :--- | :--- | :--- |
| **`Optional.of(val)`** | Non-null value ke liye `Optional` banata hai | Turant `NullPointerException` throw karega |
| **`Optional.ofNullable(val)`** | Nullable value ke liye `Optional` banata hai | `Optional.empty()` return karega *(Safe)* |
| **`Optional.empty()`** | Ek khali (empty) `Optional` object banata hai | Empty container return karega |
| **`orElse(defaultVal)`** | Value ho toh wahi, warna default value dega | Default value return karega *(Always executes)* |
| **`orElseGet(Supplier)`** | Value ho toh wahi, warna `Supplier` chalayega | Sirf tabhi execute hoga jab value empty ho *(Lazy)* |
| **`orElseThrow()`** | Value na hone par exception throw karta hai | `NoSuchElementException` ya custom exception |
| **`ifPresent(Consumer)`** | Value hone par action perform karta hai | Kuch nahi karega *(Safe)* |
| **`isPresent()` / `isEmpty()`** | Check karta hai ki value hai ya nahi | `true` ya `false` return karta hai |

---

## 💻 Quick Code Example

```java
import java.util.Optional;

public class OptionalDemo {
    public static void main(String[] args) {
        Optional<String> userName = Optional.ofNullable("Rahul");

        // 1. Safe filtering, transformation, aur lazy fallback
        String displayName = userName
                .filter(name -> name.length() > 3)
                .map(String::toUpperCase)
                .orElseGet(() -> "GUEST_USER");

        System.out.println(displayName); // Output: RAHUL

        // 2. Real-world exception handling (Spring Boot style)
        Optional<String> email = Optional.empty();
        String validEmail = email.orElseThrow(
                () -> new IllegalArgumentException("Email is required!")
        );
    }
}
# 🎯 Top Java `Optional<T>` Interview Questions & Answers

Yeh guide Java technical interviews (Core Java & Spring Boot) mein pooche jaane wale `Optional` ke sabse important questions aur unke best-practice answers ko cover karti hai.

---

## 📑 Quick Index
1. [`Optional.of()` vs `Optional.ofNullable()`](#1-optionalof-aur-optionalofnullable-mein-kya-antar-hai)
2. [`orElse()` vs `orElseGet()` (Most Asked)](#2-orelse-aur-orelseget-mein-kya-difference-hai-most-asked)
3. [Kya `Optional.get()` direct use karna chahiye?](#3-kya-humein-optionalget-direct-use-karna-chahiye)
4. [`map()` vs `flatMap()` in `Optional`](#4-optional-mein-map-aur-flatmap-mein-kya-farq-hai)
5. [Fields (Entity/DTO) aur Parameters mein `Optional` kyu nahi use karte?](#5-kya-optional-ko-class-fields-entitydto-ya-method-parameters-mein-use-karna-chahiye)
6. [`ifPresent()` vs `ifPresentOrElse()` (Java 9+)](#6-ifpresent-aur-ifpresentorelse-java-9-mein-kya-antar-hai)
7. [Java 9, 10, aur 11 ke New `Optional` Methods](#7-java-9-10-aur-11-mein-optional-mein-kaunse-naye-methods-aaye)
8. [Spring Boot & Spring Data JPA mein `Optional` ka Use](#8-spring-boot-aur-spring-data-jpa-mein-optional-kaise-use-hota-hai)

---

### 1. `Optional.of()` aur `Optional.ofNullable()` mein kya antar hai?
* **`Optional.of(value)`:** Iska use tab karein jab aapko 100% bharosa ho ki value `null` nahi hai. Agar ismein `null` pass kiya toh yeh turant `NullPointerException` throw kar dega.
* **`Optional.ofNullable(value)`:** Jab value `null` ho sakti hai, tab iska use karein. Agar value `null` hui, toh yeh exception dene ke bajaye safely `Optional.empty()` return karta hai.

---

### 2. `orElse()` aur `orElseGet()` mein kya difference hai? *(Most Asked)*
Yeh ek performance-based tricky question hai:
* **`orElse(defaultVal)`:** Iske andar likha method ya expression **hamesha execute hota hai**, bhale hi `Optional` mein value pehle se maujood ho.
* **`orElseGet(Supplier)`:** Yeh ek `Supplier` lambda leta hai aur **sirf tabhi execute hota hai jab `Optional` empty ho** *(Lazy evaluation)*.

> **💡 Best Practice:** Agar default value ek simple constant/string hai toh `orElse()` use karein, lekin agar default value kisi database call ya heavy method se aa rahi hai toh hamesha `orElseGet()` use karein.

---

### 3. Kya humein `Optional.get()` direct use karna chahiye?
**Nahi.** Bina `isPresent()` check kiye direct `.get()` call karna bad practice hai kyunki agar `Optional` khali hua toh yeh `NoSuchElementException` throw kar dega. Iske bajaye `orElse()`, `orElseGet()`, `orElseThrow()`, ya `ifPresent()` ka istemal karna chahiye.

---

### 4. `Optional` mein `map()` aur `flatMap()` mein kya farq hai?
* **`map()`:** Jab transformation function ek normal object return karta hai (jaise `User::getName` jo `String` deta hai), tab `map()` use hota hai aur result ko `Optional<String>` mein wrap kar deta hai.
* **`flatMap()`:** Jab transformation function khud ek `Optional` return karta hai (jaise `Optional<Address>`), tab `map()` use karne par `Optional<Optional<Address>>` ban jayega. Is double-wrapping ko flatten karne ke liye `flatMap()` use hota hai jo seedha `Optional<Address>` deta hai.

---

### 5. Kya `Optional` ko class fields (Entity/DTO) ya method parameters mein use karna chahiye?
**Nahi**, `Optional` ko sirf **method return types** ke liye design kiya gaya hai:
* **Serialization Issue:** `Optional` `Serializable` interface implement nahi karta. Isliye JPA Entities ya DTOs mein isko field banane se serialization aur JSON conversion (Jackson) mein errors aa sakte hain.
* **Method Parameters:** Parameter mein `Optional` lene se caller code ko zabardasti `Optional.ofNullable()` wrap karna padta hai. Iske bajaye method overloading ya normal null-check behtar hai.

---

### 6. `ifPresent()` aur `ifPresentOrElse()` (Java 9+) mein kya antar hai?
* **`ifPresent(Consumer)`:** Sirf tab chalta hai jab value maujood ho (e.g., `opt.ifPresent(System.out::println)`).
* **`ifPresentOrElse(Consumer, Runnable)`:** Java 9 mein add hua. Value hone par pehla action (`Consumer`) chalta hai, aur value empty hone par doosra fallback action (`Runnable`) chalta hai.

---

### 7. Java 9, 10, aur 11 mein `Optional` mein kaunse naye methods aaye?
* **Java 9:** `ifPresentOrElse()`, `or()` (fallback `Optional` return karne ke liye), aur `stream()` (`Optional` ko `Stream` mein convert karne ke liye).
* **Java 10:** No-argument `orElseThrow()` (jo default `NoSuchElementException` throw karta hai).
* **Java 11:** `isEmpty()` (jo `!isPresent()` ka zyada readable alternative hai).

---

### 8. Spring Boot aur Spring Data JPA mein `Optional` kaise use hota hai?
Spring Data JPA ke `JpaRepository` mein `findById(ID id)` default roop se `Optional<T>` return karta hai. Real-world backend projects mein ise global exception handling ke saath is tarah chain kiya jata hai:

```java
public User getUserById(Long id) {
    return userRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("User not found with id: " + id));
}
