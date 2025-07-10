<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Actify Wiki</h1>
<p>Welcome to the official Wiki for <strong>Actify – My Tasks</strong>, a clean and powerful productivity app to help you organize your day, manage tasks efficiently, and stay focused.</p>
<p><strong>Live Demo</strong>: <a href="https://actify.dharmikgohil.fun/">https://actify.dharmikgohil.fun</a><br>
<strong>Presented by</strong>: <a href="https://dharmikgohil.fun/">dharmikgohil.fun</a></p>
<hr>
<h2>📚 Wiki Pages</h2>
<ul>
<li>
<p>[[Getting Started]]</p>
</li>
<li>
<p>[[Project Structure]]</p>
</li>
<li>
<p>[[Features]]</p>
</li>
<li>
<p>[[Environment Setup]]</p>
</li>
<li>
<p>[[Deployment Guide]]</p>
</li>
<li>
<p>[[API Overview]]</p>
</li>
<li>
<p>[[Screenshots &amp; UI Flow]]</p>
</li>
<li>
<p>[[License &amp; Author]]</p>
</li>
</ul>
<hr>
<h1>🚀 Getting Started with Actify</h1>
<h2>1. Clone the Repository</h2>
<pre><code class="language-bash">git clone https://github.com/yourusername/actify.git
cd actify
</code></pre>
<h2>2. Install Dependencies</h2>
<h3>Backend Setup</h3>
<pre><code class="language-bash">cd server
npm install
</code></pre>
<h3>Frontend Setup</h3>
<pre><code class="language-bash">cd ../client
npm install
</code></pre>
<h2>3. Running the App Locally</h2>
<pre><code class="language-bash"># Start backend
cd server
npm run dev

# Start frontend
cd ../client
npm run dev
</code></pre>
<p>Open your browser at: <code inline="">http://localhost:5173</code></p>
<hr>
<h1>📂 Project Structure</h1>
<pre><code>actify/
├── client/       # Frontend (Vite + React)
├── server/       # Backend (Express + MongoDB)
├── public/       # Static assets
├── README.md     # Project overview
├── .env          # Environment variables
</code></pre>
<h3>Client Folder</h3>
<ul>
<li>
<p><code inline="">src/components/</code>: Reusable React components</p>
</li>
<li>
<p><code inline="">src/pages/</code>: Page-level components</p>
</li>
<li>
<p><code inline="">src/services/</code>: API calls</p>
</li>
</ul>
<h3>Server Folder</h3>
<ul>
<li>
<p><code inline="">models/</code>: MongoDB schemas</p>
</li>
<li>
<p><code inline="">routes/</code>: Express routes (task, auth, user)</p>
</li>
<li>
<p><code inline="">controllers/</code>: Logic for handling API endpoints</p>
</li>
</ul>
<hr>
<h1>✨ Features</h1>
<ul>
<li>
<p>Add, edit, and delete tasks</p>
</li>
<li>
<p>Calendar-based task scheduling</p>
</li>
<li>
<p>Smart reminders and notifications</p>
</li>
<li>
<p>Responsive and modern UI</p>
</li>
<li>
<p>Motivation system with daily reminders</p>
</li>
<li>
<p>Email-based morning &amp; night task summaries</p>
</li>
<li>
<p>Friend system (follow users and see task activity)</p>
</li>
<li>
<p>Project and team collaboration support</p>
</li>
</ul>
<hr>
<h1>⚙️ Environment Setup</h1>
<h3>Backend (.env)</h3>
<pre><code>PORT=5000
MONGO_URI=your-mongodb-uri
JWT_SECRET=your-jwt-secret
</code></pre>
<h3>Frontend (Vite - .env)</h3>
<pre><code>VITE_API_URL=https://your-backend.onrender.com/api
</code></pre>
<p>Be sure to <strong>never push .env files to GitHub</strong>.</p>
<hr>
<h1>🚀 Deployment Guide</h1>
<h2>Frontend Deployment (Vercel)</h2>
<ol>
<li>
<p>Root Directory: <code inline="">client</code></p>
</li>
<li>
<p>Build Command: <code inline="">npm run build</code></p>
</li>
<li>
<p>Output Directory: <code inline="">build</code></p>
</li>
<li>
<p>Environment Variables: Add <code inline="">VITE_API_URL</code></p>
</li>
<li>
<p>Domain: Add <code inline="">actify.dharmikgohil.fun</code></p>
</li>
</ol>
<h4>DNS Settings for actify.dharmikgohil.fun</h4>

Type | Name | Value
-- | -- | --
CNAME | actify | cname.vercel-dns.com


<h2>Backend Deployment (Render)</h2>
<ul>
<li>
<p>Root Directory: <code inline="">server</code></p>
</li>
<li>
<p>Start Command: <code inline="">npm start</code></p>
</li>
<li>
<p>Environment variables: <code inline="">PORT</code>, <code inline="">MONGO_URI</code>, <code inline="">JWT_SECRET</code></p>
</li>
<li>
<p>MongoDB: Use MongoDB Atlas or similar</p>
</li>
</ul>
<hr>
<h1>📝 API Overview</h1>
<h3>Auth</h3>
<ul>
<li>
<p><code inline="">POST /api/auth/register</code></p>
</li>
<li>
<p><code inline="">POST /api/auth/login</code></p>
</li>
</ul>
<h3>Tasks</h3>
<ul>
<li>
<p><code inline="">GET /api/tasks</code> - Get all tasks</p>
</li>
<li>
<p><code inline="">POST /api/tasks</code> - Create new task</p>
</li>
<li>
<p><code inline="">PUT /api/tasks/:id</code> - Update task</p>
</li>
<li>
<p><code inline="">DELETE /api/tasks/:id</code> - Delete task</p>
</li>
</ul>
<h3>Users &amp; Friends</h3>
<ul>
<li>
<p><code inline="">GET /api/users/me</code></p>
</li>
<li>
<p><code inline="">POST /api/users/follow/:id</code></p>
</li>
</ul>
<hr>
<h1>📷 Screenshots &amp; UI Flow</h1>
<blockquote>
<p>Add images here to demonstrate how your app looks:</p>
</blockquote>
<ol>
<li>
<p>Dashboard</p>
</li>
<li>
<p>Task List</p>
</li>
<li>
<p>Add/Edit Task Form</p>
</li>
<li>
<p>Calendar View</p>
</li>
<li>
<p>Friends Activity Panel</p>
</li>
</ol>
<hr>
<h1>📚 License &amp; Author Info</h1>
<h3>🚫 License</h3>
<p>This project is <strong>NOT open-source</strong>.</p>
<blockquote>
<p>© 2025 Dharmik Gohil – All Rights Reserved.<br>
You may <strong>not</strong> reuse, copy, modify, or redistribute this project without explicit written permission.</p>
</blockquote>
<h3>👤 Author</h3>
<p><strong>Dharmik Gohil</strong><br>
📧 Email: <a href="mailto:dharmikgohil1234@gmail.com">dharmikgohil1234@gmail.com</a><br>
📱 Mobile: +91 91737 43883<br>
🌐 Website: <a href="https://dharmikgohil.fun/">https://dharmikgohil.fun</a></p>
<p><strong>Actify is proudly presented and hosted by <a href="https://dharmikgohil.fun/">dharmikgohil.fun</a></strong></p></body></html><!--EndFragment-->
</body>
</html># 📘 Actify Wiki

Welcome to the official Wiki for **Actify – My Tasks**, a clean and powerful productivity app to help you organize your day, manage tasks efficiently, and stay focused.

**Live Demo**: [https://actify.dharmikgohil.fun/](https://actify.[dharmikgohil.fun](https://dharmikgohil.fun/))
**Presented by**: [dharmikgohil.fun](https://dharmikgohil.fun)

---

## 📚 Wiki Pages

* \[\[Getting Started]]
* \[\[Project Structure]]
* \[\[Features]]
* \[\[Environment Setup]]
* \[\[Deployment Guide]]
* \[\[API Overview]]
* \[\[Screenshots & UI Flow]]
* \[\[License & Author]]

---

# 🚀 Getting Started with Actify

## 1. Clone the Repository

```bash
git clone https://github.com/yourusername/actify.git
cd actify
```

## 2. Install Dependencies

### Backend Setup

```bash
cd server
npm install
```

### Frontend Setup

```bash
cd ../client
npm install
```

## 3. Running the App Locally

```bash
# Start backend
cd server
npm run dev

# Start frontend
cd ../client
npm run dev
```

Open your browser at: `http://localhost:5173`

---

# 📂 Project Structure

```
actify/
├── client/       # Frontend (Vite + React)
├── server/       # Backend (Express + MongoDB)
├── public/       # Static assets
├── README.md     # Project overview
├── .env          # Environment variables
```

### Client Folder

* `src/components/`: Reusable React components
* `src/pages/`: Page-level components
* `src/services/`: API calls

### Server Folder

* `models/`: MongoDB schemas
* `routes/`: Express routes (task, auth, user)
* `controllers/`: Logic for handling API endpoints

---

# ✨ Features

* Add, edit, and delete tasks
* Calendar-based task scheduling
* Smart reminders and notifications
* Responsive and modern UI
* Motivation system with daily reminders
* Email-based morning & night task summaries
* Friend system (follow users and see task activity)
* Project and team collaboration support

---

# ⚙️ Environment Setup

### Backend (.env)

```
PORT=5000
MONGO_URI=your-mongodb-uri
JWT_SECRET=your-jwt-secret
```

### Frontend (Vite - .env)

```
VITE_API_URL=https://your-backend.onrender.com/api
```

Be sure to **never push .env files to GitHub**.

---

# 🚀 Deployment Guide

## Frontend Deployment (Vercel)

1. Root Directory: `client`
2. Build Command: `npm run build`
3. Output Directory: `build`
4. Environment Variables: Add `VITE_API_URL`
5. Domain: Add `actify.dharmikgohil.fun`

#### DNS Settings for actify.dharmikgohil.fun

| Type  | Name   | Value                |
| ----- | ------ | -------------------- |
| CNAME | actify | cname.vercel-dns.com |

## Backend Deployment (Render)

* Root Directory: `server`
* Start Command: `npm start`
* Environment variables: `PORT`, `MONGO_URI`, `JWT_SECRET`
* MongoDB: Use MongoDB Atlas or similar

---

# 📝 API Overview

### Auth

* `POST /api/auth/register`
* `POST /api/auth/login`

### Tasks

* `GET /api/tasks` - Get all tasks
* `POST /api/tasks` - Create new task
* `PUT /api/tasks/:id` - Update task
* `DELETE /api/tasks/:id` - Delete task

### Users & Friends

* `GET /api/users/me`
* `POST /api/users/follow/:id`

---

# 📷 Screenshots & UI Flow

> Add images here to demonstrate how your app looks:

1. Dashboard
2. Task List
3. Add/Edit Task Form
4. Calendar View
5. Friends Activity Panel

---

# 📚 License & Author Info

### 🚫 License

This project is **NOT open-source**.

> © 2025 Dharmik Gohil – All Rights Reserved.
> You may **not** reuse, copy, modify, or redistribute this project without explicit written permission.

### 👤 Author

**Dharmik Gohil**
📧 Email: [[dharmikgohil395003@gmail.com](mailto:dharmikgohil395003@gmail.com)](mailto:dharmikgohil395003@gmail.com)
📱 Mobile: +91 9624105887
🌐 Website: [https://dharmikgohil.fun/](https://dharmikgohil.fun)

**Actify is proudly presented and hosted by [[dharmikgohil.fun](https://dharmikgohil.fun/)](https://dharmikgohil.fun)**