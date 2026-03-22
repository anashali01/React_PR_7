<div align="center">

# User Manager — React & REST API

**A single-page application for creating, viewing, updating, and deleting users.**  
Built with **React 19**, **Vite**, **Axios**, and a **JSON Server** mock API, with **Bootstrap 5** layout and **React Toastify** feedback.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

</div>

---

## Preview

<p align="center">
  <kbd>
    <img src="./src/output.png" alt="Application output — Add User form and user list table" width="780" />
  </kbd>
</p>

<p align="center"><sub>Add your own screenshot as <code>docs/app-preview.png</code> so the image above appears on GitHub.</sub></p>

---

## Live demo

| | |
| :--- | :--- |
| **Deployed app** | **[Open live site](https://YOUR-LIVE-DEMO-URL.example)** ← replace with your Vercel, Netlify, or GitHub Pages URL after deployment |

> **Note:** The app calls `http://localhost:3000` for the API. For a public live demo, deploy the frontend and either host **JSON Server** (or a compatible API) and set your API base URL via environment variables, or document that the demo is **view-only** / **local API required**.

---

## Features

- **Create users** — name, email, and password via a styled form  
- **List users** — responsive table with numbering  
- **Update** — load a user into the form and submit to patch  
- **Delete** — remove a user with confirmation via toast  
- **Feedback** — success and error notifications (React Toastify)  
- **REST integration** — `GET` / `POST` / `PATCH` / `DELETE` against JSON Server  

---

## Tech stack

| Layer | Technology |
| :--- | :--- |
| UI | React 19, Bootstrap 5 |
| Build | Vite 8 |
| HTTP | Axios, Fetch API |
| API (dev) | JSON Server (`db.json`) |
| Notifications | React Toastify |

---

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)  
- npm (comes with Node)

### Installation

```bash
git clone <your-repository-url>
cd React_PR_7
npm install
```

### Run the API (JSON Server)

In **one terminal**, from the project root:

```bash
npx json-server --watch db.json --port 3000
```

Keep this process running while you develop.

### Run the React app

In **another terminal**:

```bash
npm run dev
```

Open the URL shown in the terminal (usually `http://localhost:5173`).

### Production build

```bash
npm run build
npm run preview
```

---

## Project structure

```text
React_PR_7/
├── docs/
│   └── app-preview.png      # README screenshot (add your output image here)
├── public/
├── src/
│   ├── components/
│   │   └── Form.jsx         # Form, table, CRUD logic
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── db.json                  # JSON Server data
├── index.html
├── package.json
└── vite.config.js
```

---

## API overview (JSON Server)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/user` | List all users |
| `POST` | `/user` | Create a user |
| `PATCH` | `/user/:id` | Update a user |
| `DELETE` | `/user/:id` | Delete a user |

Base URL in code: `http://localhost:3000`.

---

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |

---

## Submission checklist

- [ ] Add **`docs/app-preview.png`** (screenshot of your running app)  
- [ ] Replace the **live demo** link with your real deployment URL  
- [ ] Confirm **JSON Server** is running when demonstrating locally  
- [ ] Run **`npm run build`** to verify the project builds  

---

## License

This project is submitted for educational purposes. Adjust the license as required by your institution.

---

<div align="center">

**Built with React · Vite · Axios · JSON Server**

</div>
