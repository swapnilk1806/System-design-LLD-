# 🧩 Low-Level Design (LLD) – System Design Repository

Welcome to the **LLD System Design** repository! This project showcases real-world LLD examples designed with SOLID principles, OOP concepts, and design patterns used in top tech interviews.

---

## 📌 Table of Contents

- [🧾 Introduction](#🧾-introduction)
- [✅ Features](#-features)
- [🎯 Purpose](#-purpose)
- [🧱 SOLID Principles](#-solid-principles)
- [📐 Design Patterns Used](#-design-patterns-used)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🧪 Examples](#-examples)
- [📚 Resources](#-resources)
- [🤝 Contributing](#-contributing)
- [⚖️ License](#-license)

---

## 🧾 Introduction

This repository contains low-level designs for real-world applications like parking lots, splitwise, ATM machines, etc. Each design follows OOP and best practices.

### ✅ Features

- 📦 Object-Oriented code structure
- ♻️ Reusable and modular components
- 🧩 Commonly used design patterns
- 🧪 Testable architecture
- 🧱 Follows SOLID principles
- 📄 Includes class diagrams and UMLs

### 🎯 Purpose

- 🧠 Understand how to convert system requirements into code
- 🔍 Practice for LLD interview rounds
- 🎓 Learn how design patterns solve real-world problems
- 💡 Build a reference for designing scalable systems

---

## 🧱 SOLID Principles

| Principle | Description |
|----------|-------------|
| **S** - Single Responsibility | A class should do one thing only |
| **O** - Open/Closed | Open for extension, closed for modification |
| **L** - Liskov Substitution | Subclasses should replace base classes seamlessly |
| **I** - Interface Segregation | Prefer many specific interfaces over one general |
| **D** - Dependency Inversion | High-level modules should depend on abstractions |

📖 [More on SOLID Principles](https://en.wikipedia.org/wiki/SOLID)

---

## 📐 Design Patterns Used

The following patterns are commonly used across projects:

| Pattern     | Usage Example              |
|-------------|----------------------------|
| 🎯 **Strategy**     | Payment modes, Discount types |
| 👁️ **Observer**     | Notification systems, Event listeners |
| 🏭 **Factory**      | Object creation for user roles or services |
| 🔄 **Singleton**    | Logging, Database connections |
| 🧩 **Decorator**    | Add-ons for tea, coffee, or food systems |
| 🧵 **Builder**      | Complex object construction (e.g., user profile) |

📖 [Design Patterns Reference](https://refactoring.guru/design-patterns)

---

## 🛠️ Tech Stack

- 💻 Language: Java / Python / C++
- 🧪 Testing: JUnit / PyTest
- 📊 UML Tools: [draw.io](https://draw.io) / [UMLet](https://www.umlet.com/)
- ☁️ Version Control: Git, GitHub

---

## 📁 Project Structure

```bash
LLD-Projects/
├── parking-lot/
│   ├── ParkingLot.java
│   ├── SlotManager.java
│   ├── README.md
├── splitwise/
│   ├── User.java
│   ├── ExpenseService.java
├── atm/
│   ├── ATM.java
│   ├── StatePattern.java
...
