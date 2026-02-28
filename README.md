# Experiment 5 – Full Stack React Application  
### Name: Kasam Vivek Reddy  
### UID: 23BAI70214  

---

## 📌 Overview

This project is an extension of Experiment 4.

In Experiment 5, Redux Toolkit is implemented for structured and scalable state management, replacing useReducer. A new Reports page is added to demonstrate advanced analytics using Redux, useMemo, and Context API while maintaining a consistent UI/UX.

---

## 🎯 Objective

- Learn structured state management using Redux Toolkit
- Replace useReducer with Redux
- Maintain global state using Context API
- Optimize derived calculations using useMemo
- Extend a multi-page React application with proper routing
- Maintain consistent UI design across pages

---

## 🚀 Features Implemented

### ✅ Redux Toolkit Implementation
- Configured Redux store using `configureStore`
- Created slice using `createSlice`
- Implemented reducers:
  - addSkill
  - removeSkill
  - updateSkillLevel
- Used `useSelector` to access state
- Used `useDispatch` to update state
- Redux state integrated across multiple components

### ✅ Context API Usage
- Global Theme Management (Light/Dark Mode)
- Context Provider wraps entire application
- Theme used in Navbar and all pages

### ✅ useMemo Optimization
Used useMemo for:
- Total skills calculation
- Strong skills count
- Average skill calculation
- Skill grading logic
- Highest skill detection
- Lowest skill detection

### ✅ New Page Added (Experiment 5 Requirement)
Reports Page includes:
- Total Skills Summary
- Overall Grade Calculation
- Skill Distribution with Progress Bars
- Highest Performing Skill
- Area for Improvement
- Dynamic UI based on Redux state

### ✅ React Router Pages
- Home
- About
- Services
- Contact
- Analytics
- Reports (New Page – Experiment 5)

---

## 🛠️ Technologies Used

- React
- React Router
- Redux Toolkit
- Context API
- useMemo
- React Bootstrap
- Vercel (Deployment)

---

## 📁 Folder Structure

```
src/
│
├── components/
│   ├── Navbar.jsx
│   ├── ThemeToggle.jsx
│
├── context/
│   └── AppContext.jsx
│
├── redux/
│   ├── store.js
│   └── slices/
│       └── appSlice.js
│
├── pages/
│   ├── Home.jsx
│   ├── Analytics.jsx
│   └── Reports.jsx
│
├── App.jsx
└── index.js
```

---

## 📊 Learning Outcomes

- Understanding centralized state management with Redux Toolkit
- Replacing local reducer logic with scalable architecture
- Managing global UI state using Context API
- Performance optimization using useMemo
- Building structured, professional React applications

---

## 🌐 Deployment

Deployed on Vercel using required naming format:

23BAI70214-5-kasam-vivek-reddy.vercel.app

---

## 📸 Screenshots

Create a folder named `screenshots` and add:

- AboutMe.png  
- Analytics.png
- ContactMe.png
- HomePage.png
- MyServices.png
- Reports.png  
