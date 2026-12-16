# 🛒 Redux E-Commerce Application

A responsive, single-page e-commerce storefront built with **React** and **Redux Toolkit**[cite: 1, 2]. This project demonstrates scalable client-side state management, asynchronous API integration, modular component architecture, and real-time shopping cart synchronization[cite: 1, 2].

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-593D88?style=for-the-badge&logo=redux&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

---

## ✨ Key Features

- **Centralized State Management:** Architected with Redux Toolkit (`configureStore` and `createSlice`) to cleanly separate product catalog state from shopping cart state[cite: 1].
- **Dynamic Product Catalog:** Fetches and renders product listings asynchronously with built-in loading and graceful error fallback states[cite: 1, 2].
- **Real-Time Cart Synchronization:** Instantaneously updates the navigation bar cart badge count and cart state across components as items are added or modified[cite: 1, 2].
- **Modular UI Architecture:** Cleanly decoupled, reusable components (`NavBar`, `ProductList`, `SingleProduct`) inspired by modern e-commerce interfaces[cite: 1, 2].

---

## 🛠️ Tech Stack & Architecture

- **Frontend Library:** React (Functional Components & Hooks)[cite: 1]
- **State Management:** Redux Toolkit (`@reduxjs/toolkit`, `react-redux`)[cite: 1]
- **Styling:** Custom CSS3 (`App.css`, `index.css`, and component-scoped stylesheets)[cite: 1]
- **Build Tool:** Create React App (`react-scripts`)[cite: 1]

### State Design (`/src/redux`)

- **`store.js`**: Configures the centralized Redux store and combines feature reducers[cite: 1].
- **`productSlice.js`**: Manages product fetching lifecycle (`idle`, `loading`, `succeeded`, `failed`) and stores catalog data[cite: 1].
- **`cartSlice.js`**: Handles cart actions, item quantities, and live badge count selectors[cite: 1].

---

## 📂 Project Structure

````text
redux-e-commerce-app/
├── public/                 # Static assets and HTML template
├── src/
│   ├── components/
│   │   ├── NavBar/         # Top navigation bar with live cart counter
│   │   ├── ProductList/    # Grid layout displaying fetched products
│   │   └── SingleProduct/  # Individual product card and action triggers
│   ├── redux/
│   │   ├── cartSlice.js    # Cart state, reducers, and actions
│   │   ├── productSlice.js # Async product fetching and catalog state
│   │   └── store.js        # Redux store configuration
│   ├── App.css             # Application-level styles
│   ├── App.js              # Root component and layout structure
│   ├── index.css           # Global styles and resets
│   └── index.js            # React DOM entry point & Redux Provider
├── .gitignore
├── package.json
└── README.md
```[cite: 1]

---

## 🚀 Getting Started

Follow these steps to run the project locally:

### Prerequisites
- **Node.js** (v16 or higher recommended)
- **npm** (v8 or higher)

### Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/redux-e-commerce-app.git
   cd redux-e-commerce-app
````
