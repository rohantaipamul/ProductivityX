# ProductivityX

A comprehensive productivity management system built with the MERN stack (MongoDB, Express, React, Node.js) and Vite. ProductivityX helps you schedule tasks, measure productivity, track performance, and generate detailed reports.

## Features

1. **Task Scheduling** - Create, manage, and schedule tasks with categories, priorities, and time tracking
2. **Productivity Measurement** - Automatically track and calculate productivity scores based on task completion
3. **Task Storage** - Store all your tasks with detailed information and history
4. **Analytics Dashboard** - Visualize your productivity data with interactive charts and Power BI integration
5. **PDF Reports** - Generate and download comprehensive productivity reports in PDF format

## Technology Stack

- **Frontend**: React 18 with Vite
- **Backend**: Node.js with Express
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Charts**: Recharts
- **PDF Generation**: PDFKit
- **Date Handling**: date-fns

## Project Structure

```
ProductivityX/
├── backend/
│   ├── middleware/
│   │   └── auth.js          # JWT authentication middleware
│   ├── models/
│   │   ├── User.js          # User model
│   │   ├── Task.js           # Task model
│   │   └── Productivity.js   # Productivity metrics model
│   ├── routes/
│   │   ├── auth.js           # Authentication routes
│   │   ├── tasks.js          # Task CRUD operations
│   │   ├── productivity.js   # Productivity tracking
│   │   ├── analytics.js      # Analytics and Power BI data export
│   │   └── reports.js        # PDF report generation
│   ├── server.js             # Express server setup
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── contexts/        # React contexts (Auth)
│   │   ├── pages/           # Page components
│   │   ├── utils/           # Utility functions
│   │   ├── App.jsx          # Main app component
│   │   └── main.jsx         # Entry point
│   ├── vite.config.js       # Vite configuration
│   └── package.json
└── README.md
```

## Installation

### Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/productivityx
JWT_SECRET=your_super_secret_jwt_key_here
```

4. Start the backend server:
```bash
# Development mode (with nodemon)
npm run dev

# Production mode
npm start
```

The backend server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the frontend directory:
```env
VITE_API_URL=http://localhost:5000/api
VITE_POWERBI_EMBED_URL=
VITE_POWERBI_ACCESS_TOKEN=
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## Usage

### Getting Started

1. **Register/Login**: Create a new account or login with existing credentials
2. **Create Tasks**: Navigate to the Tasks page and create your first task
3. **Schedule Tasks**: Use the Schedule page to view your weekly task calendar
4. **Track Productivity**: Complete tasks to automatically track your productivity
5. **View Analytics**: Check the Analytics page for detailed insights and charts
6. **Generate Reports**: Download PDF reports from the Reports page

### Task Management

- Create tasks with title, description, category, priority, scheduled date/time, and estimated duration
- Update task status: Pending → In Progress → Completed
- Track actual duration when completing tasks
- Tasks are automatically categorized and tracked for productivity metrics

### Productivity Measurement

Productivity is calculated based on:
- Task completion rate (completed vs planned)
- Time efficiency (estimated vs actual duration)
- Daily productivity scores
- Category-based time breakdown

### Analytics Dashboard

- View productivity trends over time
- Analyze tasks by category and status
- Export data in JSON or CSV format for Power BI
- Interactive charts using Recharts

### Power BI Integration

1. Export your productivity data from the Analytics page (JSON or CSV)
2. Import the data into Power BI Desktop
3. Create custom dashboards and visualizations
4. Optionally, embed Power BI dashboards using the Power BI REST API

### PDF Reports

Generate comprehensive PDF reports including:
- Summary statistics
- Daily productivity breakdown
- Task category and status analysis
- Time tracking summary
- Professional formatting

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Tasks
- `GET /api/tasks` - Get all tasks (protected)
- `GET /api/tasks/:id` - Get single task (protected)
- `POST /api/tasks` - Create task (protected)
- `PUT /api/tasks/:id` - Update task (protected)
- `DELETE /api/tasks/:id` - Delete task (protected)

### Productivity
- `GET /api/productivity` - Get productivity data (protected)
- `GET /api/productivity/current` - Get current day productivity (protected)
- `GET /api/productivity/stats` - Get productivity statistics (protected)

### Analytics
- `GET /api/analytics/dashboard` - Get dashboard data (protected)
- `GET /api/analytics/export` - Export data (JSON/CSV) (protected)

### Reports
- `GET /api/reports/pdf` - Generate PDF report (protected)
- `GET /api/reports/summary` - Get report summary (protected)

## Environment Variables

### Backend (.env)
- `PORT` - Server port (default: 5000)
- `MONGODB_URI` - MongoDB connection string
- `JWT_SECRET` - Secret key for JWT tokens

### Frontend (.env)
- `VITE_API_URL` - Backend API URL
- `VITE_POWERBI_EMBED_URL` - Power BI embed URL (optional)
- `VITE_POWERBI_ACCESS_TOKEN` - Power BI access token (optional)

## Development

### Backend Development
```bash
cd backend
npm run dev  # Uses nodemon for auto-reload
```

### Frontend Development
```bash
cd frontend
npm run dev  # Vite dev server with hot reload
```

### Building for Production

**Backend:**
```bash
cd backend
npm start
```

**Frontend:**
```bash
cd frontend
npm run build
npm run preview  # Preview production build
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

ISC

## Support

For issues and questions, please open an issue on the repository.

