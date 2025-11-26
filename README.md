<div align="center">

# 👟 Shoe-Ordering Website

### A Full-Stack Shoe E-Commerce Platform for Browsing, Ordering & Managing Shoes Online

![React](https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18.x-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-Utility--First-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**An e-commerce website to browse, order, and manage shoes — featuring product listings, cart, checkout, and order management using modern web technologies.**

| [🐛 Report Bug](https://github.com/TanayV24/shoe-ordering-website/issues) | [💡 Request Feature](https://github.com/TanayV24/shoe-ordering-website/issues)

</div>

---

## ✨ Features

### 🛒 Core E-Commerce Features
- 👟 **Product Catalog** — Browse shoes by categories, brands, sizes  
- 🔎 **Search & Filter** — Search by name, filter by size / price / brand / gender  
- 🛍️ **Shopping Cart** — Add shoes to cart, update quantity, remove items  
- ✅ **Checkout & Order Placement** — Place orders with user details, address, order summary  
- 📦 **Order Management** — View order history, order status, order details  
- 🧑‍💻 **User Authentication** — Register / login to manage cart & orders  

### 🖥️ UI & UX Features
- 📱 **Responsive Design** — Works across desktop, tablet, and mobile  
- 🎨 **Clean, Modern UI** — Styled with Tailwind CSS, smooth layout and transitions  
- ⚡ **Fast Performance** — Optimized frontend build + efficient backend APIs  
- 🔐 **Secure Data Handling** — Proper data validation & error handling  

### 🔧 Technical Features
- 🧩 **Full-Stack Architecture** — React frontend + Node.js / Express backend + MongoDB  
- 📦 **Modular Codebase** — Clean separation of concerns: components, services, API routes, models  
- 🧪 **RESTful API** — Backend API for products, cart, orders, auth  
- 🔄 **JSON-based Data Exchange** — Efficient data flow between frontend & backend  

---

## 🔧 Tech Stack

<table>
<tr>
<td width="50%" valign="top">

### Frontend
- **Framework:** React (JavaScript / TypeScript)  
- **Styling:** Tailwind CSS  
- **State Management:** React Hooks / Context (or Redux)  
- **Routing:** React Router (if used)  
- **HTTP Client:** Axios / fetch  

</td>
<td width="50%" valign="top">

### Backend & Database
- **Runtime:** Node.js  
- **Framework:** Express.js  
- **Database:** MongoDB (or other NoSQL/SQL)  
- **API Architecture:** REST  
- **Authentication:** JWT / Sessions (if implemented)  
- **Data Validation:** express-validator / custom logic  

</td>
</tr>
</table>

---

## 📋 Prerequisites

Make sure you have installed:

| Tool | Version | Link |
|------|---------|------|
| 🟢 Node.js | 16.x or higher | https://nodejs.org |
| 📦 npm / yarn / pnpm | Latest | Comes with Node.js |
| 🗄 MongoDB | Latest / Atlas or local | https://mongodb.com |
| 💻 Git | Latest | https://git-scm.com |

Check with:

```bash
node --version
npm --version
````

---

## ⚙️ Installation & Setup

### 🚀 Quick Start (Local Development)

```bash
git clone https://github.com/TanayV24/shoe-ordering-website.git
cd shoe-ordering-website
```

#### Backend setup

```bash
cd backend
npm install
```

Create `.env` file (add environment vars):

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start backend server:

```bash
npm run dev
```

#### Frontend setup (in new terminal)

```bash
cd ../frontend
npm install
npm run dev
```

Open browser at: `http://localhost:3000` (or the port shown)

---

## 🎮 How to Use

* Browse the shoe catalog
* Use filters or search to find shoes by size / brand / price
* Add items to shopping cart
* Register or login to place orders
* Checkout and confirm order
* View order history in profile

---

## 📁 Detailed Project Structure

```
shoe-ordering-website/
│
├── backend/                      # Server-side backend
│   ├── controllers/             # Handles API logic (products, orders, users, cart)
│   ├── models/                  # Database schema definitions (e.g. Product, User, Order)
│   ├── routes/                  # API routes (REST endpoints)
│   ├── middleware/              # Auth, validation, error handling
│   ├── config/                  # DB connection, env vars setup
│   ├── utils/                   # Utility functions, helpers
│   ├── server.js / app.js      # Entry point of backend
│   └── package.json             # Backend dependencies & scripts
│
├── frontend/                     # Client-side React app
│   ├── public/                   # Static assets (favicon, images)
│   ├── src/                      # Source code
│   │   ├── components/           # UI components (Navbar, ProductCard, Cart, Footer, etc.)
│   │   ├── pages/                # Page views (Home, Catalog, ProductDetail, Cart, Checkout, Profile)
│   │   ├── services/             # API call abstractions (requests to backend)
│   │   ├── context/              # State management (cart, user auth) — optional
│   │   ├── assets/               # Images, icons, styles
│   │   ├── App.jsx               # Root component / router setup
│   │   └── index.css / main CSS  # Global styles (Tailwind imports)
│   └── package.json              # Frontend dependencies & scripts
│
├── .gitignore
└── README.md                     # Documentation (this file)
```

---

## 🐛 Troubleshooting & Tips

<details>
<summary>Database not connecting / backend errors</summary>

* Check `MONGO_URI` in `.env`
* Ensure MongoDB is running (locally or remote)
* Verify backend ports & CORS settings

</details>

<details>
<summary>Frontend shows blank or styling broken</summary>

* Make sure `npm install` was run in frontend folder
* Ensure Tailwind CSS is properly configured and built
* Restart dev server after changes

</details>

<details>
<summary>Cart / Order not working</summary>

* Ensure your backend and frontend are connected to the same API URL
* Check network logs for API errors
* Confirm request/response format is correct (JSON, headers)

</details>
