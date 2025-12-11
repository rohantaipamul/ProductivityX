# Quick Setup Guide

## Prerequisites
- Node.js (v16+) installed
- MongoDB running (local or MongoDB Atlas account)

## Step-by-Step Setup

### 1. Clone/Download the Project
```bash
cd ProductivityX
```

### 2. Install Dependencies

**Option A: Install all at once (from root)**
```bash
npm run install:all
```

**Option B: Install separately**
```bash
# Backend
cd backend
npm install
cd ..

# Frontend
cd frontend
npm install
cd ..
```

### 3. Configure Backend

1. Create `.env` file in `backend/` directory:
```bash
cd backend
cp .env.example .env  # If .env.example exists, or create manually
```

2. Edit `backend/.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/productivityx
JWT_SECRET=your_super_secret_jwt_key_here
```

**For MongoDB Atlas:**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/productivityx
```

### 4. Configure Frontend

1. Create `.env` file in `frontend/` directory:
```bash
cd frontend
# Create .env file manually
```

2. Edit `frontend/.env`:
```env
VITE_API_URL=http://localhost:5000/api
```

### 5. Start MongoDB

**Local MongoDB:**
```bash
# Windows
net start MongoDB

# macOS/Linux
mongod
```

**Or use MongoDB Atlas (cloud) - no local installation needed**

### 6. Start the Application

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```
Backend will run on http://localhost:5000

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```
Frontend will run on http://localhost:3000

### 7. Access the Application

Open your browser and navigate to:
```
http://localhost:3000
```

### 8. Create Your First Account

1. Click "Register" on the login page
2. Fill in your details
3. Start creating tasks!

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running
- Check your `MONGODB_URI` in `backend/.env`
- For MongoDB Atlas, ensure your IP is whitelisted

### Port Already in Use
- Change `PORT` in `backend/.env`
- Update `VITE_API_URL` in `frontend/.env` accordingly

### CORS Errors
- Ensure backend is running before frontend
- Check that `VITE_API_URL` matches your backend URL

### Module Not Found
- Delete `node_modules` and reinstall:
```bash
rm -rf node_modules package-lock.json
npm install
```

## Production Build

### Build Frontend
```bash
cd frontend
npm run build
```

### Start Production Backend
```bash
cd backend
npm start
```

## Next Steps

1. Create tasks and schedule them
2. Complete tasks to track productivity
3. View analytics and charts
4. Generate PDF reports
5. Export data for Power BI integration

Enjoy using ProductivityX! 🚀

