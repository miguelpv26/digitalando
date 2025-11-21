# Digitalando — Digitalization Ecosystem Platform (Case Study)

Digitalando is a **comprehensive digitalization platform** designed to connect companies with the digital solutions, services, talent, and technological guidance they need. What started as a comparator for tech solutions evolved into a large-scale ecosystem focused on helping businesses navigate the complexity of the digital era.

This case study documents the areas I contributed to during the last four months of the project, focusing on frontend development, UI/UX improvements, performance optimization, and platform-wide best practices.

> **Note:** This repository is a case study. The source code belongs to Digitalando and is not publicly available.

---

## ✅ My Role

I joined Digitalando during an advanced stage of development, contributing mainly to the **frontend layer** across multiple modules of the platform. My work focused on improving performance, accessibility, and best practices, as well as expanding and refactoring key components.

### **Key Responsibilities**

* Developing new features and views in the frontend
* Refactoring complex UI components for maintainability
* Enhancing UX consistency across the platform
* Fixing bugs across marketplace, profiles, admin views, and dashboards
* Improving SEO, accessibility, and best practices (achieved **100/100** in all three areas)
* Implementing performance improvements where possible
* Collaborating with backend team for integration and certain API flows
* Supporting multilingual features (ES/EN)

---

## 🛠️ Tech Stack

### **Frontend**

* React
* React Router
* React Query (TanStack)
* Context API
* Custom Hooks
* shadcn/ui component library
* TailwindCSS & custom CSS
* Axios
* i18n JSON translation system
* Stripe integration

### **Backend**

> *While my primary focus was the frontend, I also collaborated in the backend development. The platform uses:*

* Node.js
* Express.js
* MongoDB + Mongoose
* Cloudinary (media)
* JWT authentication
* Validation middleware

### **Tools & Infrastructure**

* Git & GitHub
* REST API
* Vite/Webpack
* Cloud hosting
* CI/CD workflows

---

## 🏗️ System Architecture

```
┌───────────────────────────────────┐
│              Frontend             │
│ React + Tailwind + shadcn/ui      │
│ React Query + Custom Hooks        │
└─────────────────┬─────────────────┘
                  │ REST API
                  ▼
┌───────────────────────────────────┐
│              Backend              │
│   Node.js + Express.js            │
│   Controllers + Validation        │
│   Auth (JWT) + Middleware         │
└─────────────────┬─────────────────┘
                  │ Mongoose ODM
                  ▼
┌───────────────────────────────────┐
│              Database             │
│              MongoDB              │
└───────────────────────────────────┘
```

---

## 🔍 Performance, Accessibility & SEO Improvements

One of my core responsibilities was raising global quality scores across the app. Through systematic restructuring, fixes, and optimizations, I achieved:

* **SEO: 100 / 100**
* **Accessibility: 100 / 100**
* **Best Practices: 100 / 100**

### **Key Improvements**

* Refactored key React components to avoid unnecessary renders
* Lazy-loaded heavy modules to reduce initial bundle size
* Replaced deprecated patterns with modern React best practices
* Improved semantic HTML for accessibility
* Added missing aria-labels, alt attributes, landmarks, and roles
* Removed unused libraries and dead code
* Optimized images and media loading
* Ensured responsive consistency across dozens of views
* Improved metadata, OpenGraph tags, and document structure

---

## 📦 AI Training & Integration

Digitalando incorporates AI-powered capabilities to enhance automation and intelligent decision-making:

* Model training using curated internal datasets
* Preprocessing and vectorization workflows
* Integrated backend model inference endpoints
* AI-driven recommendations, predictions, and workflow enhancements
* Versioned model lifecycle and continuous improvement pipeline

---

## 📦 Platform Features

Digitalando is a large-scale platform composed of many interconnected modules. Below is a categorized overview.

### **Marketplace**

* Software comparison
* Services marketplace
* Freelance talent discovery
* Events and public-interest tech activities
* Rich filters and search capabilities

### **Corporate Tools**

* Corporate profiles
* Team management
* Services, solutions, and certifications
* Manuals and documentation system

### **Digital Profiles**

* User digital identity pages
* Experience, education, languages, technologies
* Skill-based components and dashboards

### **Recruitment & Talent**

* Vacancy creation
* Candidate matching
* Talent search with advanced filters
* Recruiter dashboard

### **Content & Community**

* Blog system with editor
* Testimonials and landing features
* Demo experiences
* Multilanguage support (ES/EN)

### **Admin Panel**

* Events administration
* Services and solutions management
* References, certifications, manuals tables
* User and corporate oversight

---

## 🧩 My Key Contributions

Across the final months of development, my tasks touched many layers of the system.

### **Frontend Work**

* Built and improved marketplace components (cards, filters, UI modules)
* Refactored several complex components (uploaders, galleries, forms)
* Improved performance in the blog, digital profile, corporate, and admin areas
* Enhanced modals, forms, sliders, and dynamic UI components
* Improved layout consistency and responsive design across the platform

### **Cross‑Platform Improvements**

* Introduced accessibility fixes in dozens of components
* Standardized error handling patterns
* Improved i18n usage and added missing translations
* Helped debug and patch issues in routing and context logic

### **Backend Collaboration**

* Adjusted or added minor endpoints for integrations
* Helped debug issues in Express routes
* Worked with controllers for certain validation and upload flows

---

## 🧠 Development Decisions

During my contribution period, I made several decisions that positively impacted the platform:

* Adopted component reuse patterns to reduce duplicated UI logic
* Consolidated styles using shadcn/ui and updated Tailwind tokens
* Introduced custom hooks to simplify logic across modules
* Helped migrate legacy components into the updated UI system
* Improved file structure consistency inside feature folders
* Ensured all new code followed accessibility and SEO rules

---

## 📸 Screenshots

*The following screenshots avoid exposing private data.*

![Landing Page](/assets/screenshots/landing.png)
![Digital Profile](/assets/screenshots/digital-profile.png)
![Solution Search](/assets/screenshots/solutions.png)
![Payment Gateway](/assets/screenshots/payment.png)
![AI integration](/assets/screenshots/ai.png)

---

## 📚 What I Learned

Working on Digitalando strengthened my experience in:

* Large-scale React applications
* Maintaining and expanding existing codebases
* Refactoring complex user interfaces
* Implementing accessibility fixes at scale
* Performance optimization in a production environment
* Coordinating with backend developers in cross-functional teams
* Managing UI systems with shadcn/ui + Tailwind

---

## ✅ Summary

Digitalando is a large, multi‑module platform designed to accelerate business digitalization by connecting companies with technology, services, talent, and community. My contribution focused on:

* Improving platform quality (SEO, accessibility, best practices)
* Expanding and refactoring frontend components
* Enhancing UX consistency
* Supporting backend flows and integrations
* Reducing technical debt and improving maintainability

The project was an excellent opportunity to work on a mature codebase, collaborate in a team environment, and deliver meaningful improvements to a platform with substantial scope and ambition.
