# Access_Specifiers

Swift provides Access Control to restrict how properties, methods, classes, structs, enums, and functions can be accessed from different modules/files.

# Swift Access Control

This repository demonstrates all **Swift Access Control Levels** (`open`, `public`, `internal`, `fileprivate`, `private`) using a simple and practical iOS/UIKit-based example.  
The goal is to help developers understand how and when to use each access level in real iOS projects, including modular apps, frameworks, utility files, and controllers.

---

## 🚀 What This POC Covers

### ✔ `open`
- Can be accessed outside the module
- Allows subclassing + overriding outside the module  
- Used mostly in frameworks

### ✔ `public`
- Accessible outside the module
- Does **not** allow subclassing/overriding outside module  
- Ideal for API models, constants, utilities

### ✔ `internal` (Default)
- Accessible only within the module (i.e., inside the app target)
- Great for services, managers, and business logic

### ✔ `fileprivate`
- Accessible only inside the current Swift file
- Used for helper methods or file-specific utilities

### ✔ `private`
- Accessible only inside the class/struct/extension in which it is written
- Used for strict encapsulation

---

## 📁 Project Structure


