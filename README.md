# Blackcoffer Data Visualization Dashboard

A full-stack analytics dashboard built with React + Vite, Node.js + Express, and MongoDB Atlas.

## Tech Stack
- **Frontend**: React 18 + Vite + Tailwind CSS + Recharts
- **Backend**: Node.js + Express
- **Database**: MongoDB Atlas

## Project Structure
```
blackcoffer-dashboard/
├── backend/          # Express API server
└── frontend/         # React + Vite app
```
#ScreenShots--->
![alt text](<Screenshot 2026-05-14 133139.png>)
![alt text](image.png)



## Setup Instructions

### 1. MongoDB Atlas
1. Create a free cluster at https://cloud.mongodb.com
2. Create a database user with read/write access
3. Whitelist your IP (or 0.0.0.0/0 for all)
4. Copy your connection string

### 2. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env → paste your MongoDB connection string
```

### 3. Import JSON Data
Place your `jsondata.json` file inside `backend/scripts/` then run:
```bash
cd backend
node scripts/importData.js
```

### 4. Start Backend
```bash
cd backend
npm run dev      # development (nodemon)
# or
npm start        # production
```
Server runs on http://localhost:5000

### 5. Frontend Setup
```bash
cd frontend
npm install
npm run dev

## Features
- Interactive data visualization dashboard
- Dynamic filtering system
- MongoDB Atlas integration
- RESTful APIs
- Responsive UI design
- Real-time chart updates
- KPI analytics cards
- Scatter, Pie, Line, and Bar charts

```
App runs on http://localhost:5173

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/filters | All available filter options |
| GET | /api/stats | Summary statistics |
| GET | /api/charts/intensity-by-year | Line chart data |
| GET | /api/charts/topics | Topics distribution |
| GET | /api/charts/regions | Region breakdown |
| GET | /api/charts/countries | Country breakdown |
| GET | /api/charts/sectors | Sector breakdown |
| GET | /api/charts/pestle | PESTLE analysis |
| GET | /api/charts/scatter | Likelihood vs Relevance |
| GET | /api/charts/sources | Source distribution |

All endpoints accept query params: `end_year`, `topic`, `sector`, `region`, `pestle`, `source`, `country`, `city`, `swot`

## Filter Parameters (comma-separated for multiple values)
- `end_year=2020`
- `sector=Energy,IT`
- `region=Northern America`
- `pestle=Political`
- `country=United States`
