# 📝 Note Hub

A secure, high-performance web application designed for seamless personal note management and organization. **Note Hub** provides users with a private workspace to capture ideas, structure thoughts with dynamic tags, and instantly retrieve information through advanced filtering, all wrapped in a modern, mobile-first user interface.

---

## 🚀 Tech Stack

![Next.js](https://img.shields.io/badge/Next.js_15-black?style=for-the-badge&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=for-the-badge)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![CSS Modules](https://img.shields.io/badge/CSS__Modules-000000?style=for-the-badge&logo=css3)
![Vercel](https://img.shields.io/badge/Deployed_on_Vercel-000000?style=for-the-badge&logo=vercel)

---

## ✨ Core Features

* **🔒 Robust Authentication & Session Control**
  Integrated secure user onboarding, login/logout workflows, and persistent session management to guarantee strict data privacy.
  
* **📂 Full CRUD Operations for Notes**
  Enables users to create, read, update, and delete personal notes smoothly with real-time state updates.

* **🏷️ Smart Tagging System**
  Allows efficient content organization using a flexible combination of predefined categories and custom, user-generated tags.

* **🔍 Instant Search & Multi-Criteria Filtering**
  Features full-text search capability and granular filtering, enabling users to isolate notes by title, body text, or specific tags within milliseconds.

* **👤 Dynamic Account Management**
  Includes a dedicated profile section where users can securely view, manage, and update their personal credentials and account details.

* **📱 Cross-Device Optimization**
  Engineered with a responsive, mobile-first design philosophy using CSS Modules to ensure an adaptive and flawless UX across desktop, tablet, and smartphone screens.

---

## 🛠️ Architecture & State Implementation

* **State Management:** Leveraging `Zustand` for lightweight, predictable global state, eliminating unnecessary re-renders during intensive CRUD operations.
* **API Communication:** Utilizing `Axios` instances with centralized interceptors for clean, reusable HTTP requests to backend REST endpoints.
