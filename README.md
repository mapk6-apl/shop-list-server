# 🗄️ Shop List Server
The backend for My Shop Aisle — a lightweight json-server API that stores users, profiles, and shopping list items for the frontend app to read and write to.

🚀 **Live API:** [https://your-render-url.onrender.com](https://shop-list-server.onrender.com)

🔗 **Used by:** [My Shop Aisle (frontend)](https://github.com/mapk6-apl/my-shop-aisle) · [Live App](https://my-shopping-aisle.vercel.app/)

---

## 📖 About This Server
> This is a `json-server` instance that acts as the single source of truth for My Shop Aisle. It stores three collections — `users`, `profiles`, and `items` — and serves them over a simple REST API. The live frontend talks to this server for every register, login, and shopping list action, so anyone using the deployed app is reading and writing to this same database.

---

## 📡 Available Endpoints
Base URL: `http://localhost:3001` locally, or the live Render URL above.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/users` | List all users. Supports `?email=` to find a user by email. |
| `POST` | `/users` | Create a new user (called during registration). |
| `GET` | `/users/:id` | Get a single user by ID. |
| `PATCH` | `/users/:id` | Update a user (used for password changes). |
| `GET` | `/profiles` | List all profiles. Supports `?userId=` to find a profile by owner. |
| `POST` | `/profiles` | Create a new profile (called during registration). |
| `PATCH` | `/profiles/:id` | Update a profile's name, surname, cell number, or avatar. |
| `GET` | `/items` | List all shopping list items. Supports `?userId=` to filter by owner. |
| `POST` | `/items` | Add a new shopping list item. |
| `PATCH` | `/items/:id` | Edit an existing item. |
| `DELETE` | `/items/:id` | Delete an item. |

---

## 🛠️ Tools Used to Build It
*   **json-server:** Turns a plain `db.json` file into a full REST API with almost no setup.
*   **Node.js:** Runs the server itself.
*   **Render:** Hosts the live API so the deployed frontend has something to talk to 24/7.

---

## ⚙️ How to Run It on Your Computer
```bash
git clone https://github.com/mapk6-apl/shop-list-server
cd shop-list-server
npm install
npm start
```
This starts the server at `http://localhost:3001`, reading and writing to `db.json` in this folder. Any change made through the API updates that file directly.

To connect a locally running frontend to this server instead of the live one, point `API_BASE_URL` in the frontend's `src/api/config.ts` to `http://localhost:3001`.

---

## 📝 A Note on Deployment
This server runs on Render's free tier, which spins down after 15 minutes of no activity. The first request after a period of inactivity can take 30–60 seconds while it wakes back up — this is expected behavior, not a bug.

---

## 📝 Credits
Copyright © 2026 My Shop Aisle. All rights reserved.
No one may distribute or modify this code.
