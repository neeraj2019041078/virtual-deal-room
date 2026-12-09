# 🤝 Virtual Deal Room — MERN

A **virtual deal room** web application for creating and managing deals, built with **React (Vite)** and a **Node.js / Express / MongoDB** backend. *(Work in progress.)*

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

---

## ✨ Features

- 🔐 **Authentication** — register / login with **bcryptjs** password hashing and **JWT** (`authRoutes`)
- 💼 **Deals** — create, update and fetch deals (`dealRoutes`)
- 📎 **File uploads** with **Multer** (stored in `server/uploads`)
- 🗄️ **MongoDB (Mongoose)** models, Express controllers and auth middleware

---

## 🏗️ Project Structure

```
virtual-deal-room/
├── client/              # React + Vite frontend
└── server/
    ├── config/          # DB connection
    ├── controllers/
    ├── middleware/      # JWT auth
    ├── models/
    ├── routes/          # authRoutes.js, dealRoutes.js
    ├── uploads/
    └── index.js
```

---

## 🚀 Run

```bash
cd server
npm install
npm run dev      # nodemon index.js

cd ../client
npm install
npm run dev
```

Create `server/.env` with your MongoDB URI and JWT secret (keep it out of git).

---

## 👨‍💻 Author

**Neeraj Verma** — [LinkedIn](https://www.linkedin.com/in/neeraj2000/) · [GitHub](https://github.com/neeraj2019041078)
