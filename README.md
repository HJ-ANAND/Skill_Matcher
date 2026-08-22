# Skill Matcher

A full-stack web application for managing employee skills and project assignments. Built with React.js & Vite for the frontend and Node.js/Express with MongoDB for the backend.

## 🚀 Live Demo & Deployment

* **Frontend App (Vercel)**: [https://skill-matcher-sand.vercel.app](https://skill-matcher-sand.vercel.app)
* **Backend API (Render)**: [https://skill-matcher-3zrn.onrender.com](https://skill-matcher-3zrn.onrender.com)

### 🔑 Demo Credentials
To log in and test the application:
* **User ID**: `admin`
* **Password**: `admin123`

---

## Features

- **Employee Management**: Add, view, edit, and delete employees with their skills and proficiency levels.
- **Project Management**: Create and manage projects with specific skill requirements and task notes.
- **Smart Skill Matching**: Automatically match employees to projects based on skill requirements.
- **Group Creation**: Form specialized project teams and groups with selected matched candidates.
- **Responsive Dashboard**: Built with modern Tailwind CSS styling and interactive visuals.

---

## Tech Stack

### Frontend
- React 19 & Vite
- Tailwind CSS v4
- React Router DOM
- Axios & Fetch API

### Backend
- Node.js & Express.js
- MongoDB Atlas & Mongoose
- JSON Web Token (JWT) & bcryptjs
- CORS & dotenv

---

## Deployment Configuration

### 1. Database (MongoDB Atlas)
* Hosted on **MongoDB Atlas**
* IP Whitelist: Allow access from anywhere (`0.0.0.0/0`)

### 2. Backend (Render)
* **Root Directory**: `backend`
* **Build Command**: `npm install`
* **Start Command**: `node server.js`
* **Environment Variables**:
  * `MONGO_URI` (or `MONGODB_URI`): Your MongoDB Atlas connection string
  * `PORT`: `5000`

### 3. Frontend (Vercel)
* **Framework Preset**: Vite
* **Root Directory**: `frontend`
* **Build Command**: `npm run build`
* **Environment Variables**:
  * `VITE_API_BASE_URL`: `https://skill-matcher-3zrn.onrender.com`

---

## Local Development Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/HJ-ANAND/Skill_Matcher.git
   cd Skill-Matcher
   ```

2. **Backend Setup**:
   ```bash
   cd backend
   npm install
   # Create a .env file with:
   # MONGO_URI=your_mongodb_connection_string
   # PORT=5000
   npm run dev # or npx nodemon
   ```

3. **Frontend Setup**:
   ```bash
   cd ../frontend
   npm install
   npm run dev
   ```
   Open your browser at `http://localhost:5173`.

---

## API Endpoints

### Employees
- `GET /api/employees/all` - Fetch all employees
- `POST /api/employees/add` - Add a new employee
- `DELETE /api/employees/:id` - Delete employee by ID
- `PATCH /api/employees/:id/skills` - Update employee skills

### Projects
- `GET /api/projects/all` - Fetch all projects
- `POST /api/projects/add` - Create a new project
- `DELETE /api/projects/:id` - Delete project by ID
- `POST /api/projects/:id/notes` - Add note to project
- `PATCH /api/projects/:id/notes/:noteId/toggle` - Toggle note status

### Matching & Groups
- `POST /api/match/project` - Match employees for a project
- `GET /api/groups` - Get created employee groups
- `POST /api/groups` - Create a new employee group
- `DELETE /api/groups/:id` - Delete group

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
