# DecodeLabs Project 2: Backend API Development 🚀

Welcome to the documentation for **Project 2: Backend API Development** under the **DecodeLabs Industrial Training Kit Framework (Batch 2026)**. 

This project transitions from frontend styling into pure application logic, serving as the essential data pipeline layer. Built entirely using native Node.js standard modules without heavy external framework abstractions, this application showcases robust asynchronous processing, structured entry validation workflows, and RESTful routing conventions.

---

## 🛠️ Key Architectural Strengths

*   **Pure Core Foundations:** Engineered completely with vanilla Node.js `http` modules, satisfying core structural training criteria without third-party libraries.
*   **Layered Input Guardrails:** Features separate validation tiers checking for absolute payloads (syntactic) and parsing acceptable internal properties (semantic).
*   **RESTful Routing Convention:** Implements dedicated, predictable API endpoint maps handling structured JSON data streams.

---

## 🧭 System Endpoints Matrix

| HTTP Method | API Routing Pathway | Action Description | Expected HTTP Response |
| :--- | :--- | :--- | :--- |
| **GET** | `/users` | Pulls the active user roster collection. | `200 OK` |
| **POST** | `/users` | Validates data payload and creates a new user. | `201 Created` |

---

## 🚀 Setting Up the Application

### 1. Prerequisites
Ensure you have Node.js installed on your computer. You can check your version by typing this in your terminal:
```bash
node -v
