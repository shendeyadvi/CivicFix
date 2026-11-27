# 🏛️ CivicFix — AI-Powered Civic Issue Reporting Platform

**CivicFix** is a modern, AI-driven civic issue reporting and municipal operations platform designed for citizens and municipal authorities in **Pune**. It enables citizens to report neighborhood issues in seconds using AI photo analysis and allows municipal officers to manage, assign, and resolve civic complaints in real time.

---

## ✨ Features

### 👤 Citizen Portal & AI Reporting
- **🤖 AI Photo Vision Analysis**: Upload a photo of a pothole, broken streetlight, or garbage overflow, and AI automatically fills the title, description, category, priority, and department.
- **📍 1-Tap Geolocation**: Automatically fetches live GPS coordinates or allows manual address entry.
- **🗺️ Live Interactive City Map**: View real-time reported complaints mapped across Pune wards using Google Maps integration.
- **📋 My Reports & Issue Tracking**: Monitor ticket status (*Pending Verification*, *In Progress*, *Resolved*) and delete submitted reports when needed.

### 🏛️ Municipal Authority Operations Center
- **📊 Real-Time Operations Dashboard**: Monitor incoming complaints, triage queues, and operational stats (*Total Complaints*, *In Progress*, *Resolved*, *Overdue*).
- **📋 Complaint Queue Management**: Review, verify, assign departments (*Roads*, *Sanitation*, *Water*, *Electrical*), update workflow statuses, or delete invalid records.
- **🗺️ Jurisdiction Map**: Geographic visualization of complaints across Pune municipal zones.
- **📈 Department SLA Performance**: Track resolution rates and target turnaround times across departments.

---

## 🛠️ CivicFix Technology Stack (PPT-Aligned)

Exact technologies and versions powering the platform:

### 🌐 Frontend
- **React 19**
- **TypeScript**
- **Vite 8**
- **Tailwind CSS 3**

### ⚙️ Backend
- **Node.js**
- **Express 5**
- **REST API**
- **Vercel Serverless Functions**

### 🗄️ Database
- **Neon PostgreSQL**
- **Prisma ORM 6**

### 🤖 Artificial Intelligence
- **Google Gemini API**
- **@google/genai**

### 🔐 Authentication & Security
- **Google Identity Services**
- **JSON Web Tokens (JWT)**
- **bcryptjs**
- **Role-Based Access Control (RBAC)**

### 🚀 Deployment
- **Vercel**

---

## 🏗️ Architecture Overview

CivicFix follows a layered full-stack architecture consisting of:

- **Presentation Layer**: Responsive React-based citizen portal and authority dashboard.
- **Application Layer**: Node.js and Express backend handling REST API requests, authentication, complaint management, and workflows.
- **AI Integration Layer**: Google Gemini API for image analysis, irrelevant-image detection, and AI-assisted complaint categorisation.
- **Data Layer**: Neon PostgreSQL with Prisma ORM for managing users, complaints, upvotes, and timeline events.
- **Security Layer**: JWT authentication, bcryptjs password hashing, and role-based access control.

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have **Node.js** (v18 or higher) installed on your system.

### 2. Installation
Clone the repository and install dependencies:
```bash
npm install
```

### 3. Start Development Server
Run the local dev server:
```bash
npm run dev
```
Open your browser and navigate to `http://localhost:5173`.

### 4. Build for Production
To create an optimized production build:
```bash
npm run build
```

---

## 📄 License
This project is open source and available under the **MIT License**.
