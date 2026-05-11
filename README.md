# 🧱 SOLID Principles

A simple reference for the 5 SOLID principles — the foundation of clean, maintainable code.

---

## 📚 Table of Contents

- [Single Responsibility](#single-responsibility)
- [Open / Closed](#open--closed)
- [Liskov Substitution](#liskov-substitution)
- [Interface Segregation](#interface-segregation)
- [Dependency Inversion](#dependency-inversion)

---

## 1️⃣ Single Responsibility Principle (SRP)

> A class should have one, and only one, reason to change.

Every class or module should do **one thing only**.  
If a class handles both user logic and email sending — that's two responsibilities, split them.

---

## 2️⃣ Open / Closed Principle (OCP)

> Open for extension, closed for modification.

You should be able to add new behavior **without changing existing code**.  
Extend through inheritance or interfaces — don't touch what already works.

---

## 3️⃣ Liskov Substitution Principle (LSP)

> Subclasses should be replaceable by their parent class without breaking the app.

If class `B` extends class `A`, then anywhere you use `A` you should be able to use `B` with no issues.  
If the child class breaks the behavior of the parent — your design is wrong.

---

## 4️⃣ Interface Segregation Principle (ISP)

> Don't force a class to implement methods it doesn't need.

Split large interfaces into smaller, focused ones.  
A class should only implement what's relevant to it — nothing more.

---

## 5️⃣ Dependency Inversion Principle (DIP)

> Depend on abstractions, not on concrete implementations.

High-level modules shouldn't depend on low-level modules directly.  
Both should depend on an interface — this makes your code flexible and easy to swap.

---

## 💡 Quick Summary

| Principle | One Line |
|---|---|
| SRP | One class, one job |
| OCP | Extend don't modify |
| LSP | Children must honor parent's contract |
| ISP | Small focused interfaces |
| DIP | Depend on abstractions |

---
