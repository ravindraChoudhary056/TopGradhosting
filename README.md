<h1 align="center"> <==TopGrab Job Portal==></h1>

<p align="center">
  <b>Full-Stack Job Portal Application built with Next.js 15, TypeScript, React, and MongoDB.</b><br>
  Follow this guide to set up and run the project smoothly!
</p>

---

## 🧭 Quick Start
| Step | Command |
|------|----------|
| Clone Repository | `git clone <repo-link>` |
| Install Dependencies | `npm install` |
| Start MongoDB | `brew services start mongodb-community` (Mac) |
| Run Dev Server | `npm run dev` |
| Access App | [http://localhost:3000](http://localhost:3000) |

---

## 🧩 Prerequisites

Ensure the following software is installed **before** starting:

### 🟢 Node.js (v18.0.0 or higher)
- Download: [Node.js Official Site](https://nodejs.org/)
- Recommended: **LTS version**
- Verify installation:
  ```bash
  node --version
  npm --version
  ```

### 🟣 MongoDB (v6.0 or higher)

You can use **Local MongoDB** or **MongoDB Atlas** (recommended for beginners).

#### ➤ Local Installation
- Download: [MongoDB Community Server](https://www.mongodb.com/try/download/community)
- Start MongoDB service:
  - Default connection: `mongodb://localhost:27017`

#### ☁️ MongoDB Atlas (Cloud)
- Sign up: [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- Create a free cluster
- Copy your connection string from the Atlas dashboard

### 💻 Code Editor
- Recommended: [VS Code](https://code.visualstudio.com/)

### 🧰 Git (Optional)
- Download: [https://git-scm.com/downloads](https://git-scm.com/downloads)

---

## ⚙️ Setup Guide

### **Step 1: Verify Prerequisites**
Run:
```bash
node --version
npm --version
mongod --version
```
Ensure all versions meet the requirements.

---

### **Step 2: Navigate to Project Directory**
```bash
git clone <repo-link>
cd <project-folder>
```

---

### **Step 3: Install Dependencies**
```bash
npm install
# or
pnpm install
```

---

### **Step 4: Configure Environment Variables**

Create a `.env.local` file in your project root.

#### 🪄 Commands to create `.env.local`:
```bash
# Windows (PowerShell)
New-Item -Path .env.local -ItemType File

# Windows (CMD)
type nul > .env.local

# Linux/Mac
touch .env.local
```

Add:
```env
MONGODB_URI=mongodb://localhost:27017/project
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production-123456789
```

> 💡 **Tip:**  
> Replace `MONGODB_URI` with your **Atlas URI** if using MongoDB Atlas.  
> Example:
> ```
> MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/project
> ```

---

### **Step 5: Start MongoDB (If Local)**

#### 🪟 Windows:
```bash
net start MongoDB
```

#### 🐧 Linux:
```bash
sudo systemctl start mongod
```

#### 🍎 Mac:
```bash
brew services start mongodb-community
```

> Skip this step if using **MongoDB Atlas**.

---

### **Step 6: Build (Optional)**
```bash
npm run build
```

---

### **Step 7: Run the App**
```bash
npm run dev
# or
pnpm dev
```

Expected output:
```
→ ready started server on 0.0.0.0:3000
→ event compiled client and server successfully
```

---

### **Step 8: Access the App**
👉 Open your browser and visit:  
[http://localhost:3000](http://localhost:3000)

---

## 👥 Dummy User Credentials

### 🎯 Job Seeker Account
```
Username: final_tester
Password: final_tester
Email: tester@gmail.com
First Name: tester
Last Name: kumar
```

### 🏢 Employer Account
```
Username: final_tester_emp
Password: final_tester
Email: final_tester@gmail.com
Company Name: ""
First Name: tester
Last Name: Sharma
```

---

## 📝 Registration Steps

1. Visit [http://localhost:3000](http://localhost:3000)
2. Click **Register**
3. Choose:
   - 👨‍💻 Job Seeker — looking for jobs
   - 🏢 Employer — posting jobs
4. Fill out the form
5. Log in after registration

---

## 🧯 Troubleshooting

| Issue | Solution |
|-------|-----------|
| `MONGODB_URI is not defined` | Ensure `.env.local` exists with correct variables |
| `Cannot connect to MongoDB` | Verify MongoDB service or Atlas URI |
| `Port 3000 already in use` | Stop other apps or use `npm run dev -- -p 3001` |
| `Module not found` | Delete `node_modules` + `package-lock.json`, then reinstall |
| `JWT_SECRET not found` | Add `JWT_SECRET` in `.env.local` |

---

## 📂 Project Structure

| Directory | Description |
|------------|-------------|
| `app/` | Next.js app router pages & API routes |
| `components/` | Reusable React components |
| `lib/` | Utilities, database connection, models |
| `public/` | Static assets (images, icons, etc.) |
| `styles/` | Global CSS styles |

**Important Files:**
- `package.json` → Project dependencies & scripts  
- `next.config.mjs` → Next.js configuration  
- `tsconfig.json` → TypeScript setup  
- `.env.local` → Environment variables  

---

## 🧠 Available Scripts

| Command | Description |
|----------|-------------|
| `npm run dev` | Start dev server |
| `npm run build` | Create production build |
| `npm run start` | Run production build |
| `npm run lint` | Check code quality |

---

## ⚡ Additional Notes

- 🔐 Auth handled with **JWT (JSON Web Tokens)**
- 🔑 Passwords hashed using **bcrypt**
- 🧱 Database: `project` (changeable in `lib/mongodb.ts`)
- 👥 Roles supported: Job Seeker, Employer
- 🔄 Supports **Hot Reloading** during development

---

## 🆘 Support

If you face issues:
1. Check terminal logs for errors  
2. Confirm all prerequisites installed  
3. Verify MongoDB connection  
4. Ensure `.env.local` is configured correctly  

---

<p align="center">✨ <b>End of README</b> ✨</p># TopGrab
