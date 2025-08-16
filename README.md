# YouTube Analytics Dashboard

A local web dashboard for tracking YouTube competitor channels, analyzing video performance, and identifying trending topics. Built with React, TypeScript, Node.js, and SQLite.

## 🚀 Features

- **Dashboard Overview**: KPI cards, top performing videos, trending keywords
- **Channel Management**: Add, view, and manage competitor channels
- **Video Performance**: Deep dive into video analytics with filtering
- **Competitor Profiles**: Detailed channel analysis and metrics
- **Trending Topics**: Keyword extraction and frequency analysis
- **Local Storage**: All data stored locally in SQLite database
- **No Authentication**: Single-user local application

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development
- **Tailwind CSS** for styling
- **React Router** for navigation
- **Lucide React** for icons
- **Recharts** for data visualization

### Backend
- **Node.js** with Express
- **TypeScript** for type safety
- **SQLite** for local database
- **YouTube Data API** for data fetching
- **CORS** enabled for local development

## 📦 Installation

### Prerequisites
- Node.js v22.16.0 or higher
- npm or yarn package manager

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd youtube-analytics-dashboard
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Set up environment variables**
   ```bash
   cd ../backend
   cp env.example .env
   ```
   
   Edit `.env` and add your YouTube API key:
   ```
   YOUTUBE_API_KEY=your_youtube_api_key_here
   ```

## 🚀 Running the Application

### Development Mode

1. **Start the backend server**
   ```bash
   cd backend
   npm run dev
   ```
   Server will run on http://localhost:3001

2. **Start the frontend development server**
   ```bash
   cd frontend
   npm run dev
   ```
   Frontend will run on http://localhost:5173

### Production Build

1. **Build the frontend**
   ```bash
   cd frontend
   npm run build
   ```

2. **Build the backend**
   ```bash
   cd backend
   npm run build
   ```

3. **Start production server**
   ```bash
   cd backend
   npm start
   ```

## 📊 API Endpoints

### Analytics
- `GET /api/analytics/dashboard` - Dashboard overview data
- `GET /api/analytics/keywords` - Trending keywords
- `GET /api/analytics/channels/comparison` - Channel comparison data
- `GET /api/analytics/videos/performance` - Video performance over time

### Channels
- `GET /api/channels` - Get all channels
- `GET /api/channels/:id` - Get specific channel
- `POST /api/channels` - Add new channel
- `PUT /api/channels/:id` - Update channel
- `DELETE /api/channels/:id` - Delete channel

### Videos
- `GET /api/videos` - Get all videos (with optional channel filter)
- `GET /api/videos/outliers` - Get outlier videos
- `POST /api/videos` - Add new video
- `POST /api/videos/batch` - Add multiple videos

## 🗄️ Database Schema

### Channels Table
```sql
CREATE TABLE channels (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  subscribers INTEGER DEFAULT 0,
  avg_engagement REAL DEFAULT 0,
  source TEXT CHECK(source IN ('subscription', 'manual')) DEFAULT 'manual',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Videos Table
```sql
CREATE TABLE videos (
  id TEXT PRIMARY KEY,
  channel_id TEXT NOT NULL,
  title TEXT NOT NULL,
  views INTEGER DEFAULT 0,
  likes INTEGER DEFAULT 0,
  comments INTEGER DEFAULT 0,
  upload_date TEXT NOT NULL,
  tags TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (channel_id) REFERENCES channels (id) ON DELETE CASCADE
);
```

### Keywords Table
```sql
CREATE TABLE keywords (
  keyword TEXT PRIMARY KEY,
  frequency INTEGER DEFAULT 1,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the backend directory:

```env
# Server Configuration
PORT=3001
NODE_ENV=development

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173

# YouTube API Configuration
YOUTUBE_API_KEY=your_youtube_api_key_here

# Database Configuration
DB_PATH=./youtube_analytics.db
```

### YouTube API Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable YouTube Data API v3
4. Create credentials (API Key)
5. Add the API key to your `.env` file

## 📁 Project Structure

```
youtube-analytics-dashboard/
├── backend/
│   ├── src/
│   │   ├── database/
│   │   │   └── database.ts
│   │   ├── routes/
│   │   │   ├── analytics.ts
│   │   │   ├── channels.ts
│   │   │   └── videos.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── Layout.tsx
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── ChannelList.tsx
│   │   │   ├── VideoPerformance.tsx
│   │   │   ├── CompetitorProfile.tsx
│   │   │   └── TrendingTopics.tsx
│   │   ├── lib/
│   │   │   └── api.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── App.tsx
│   │   └── index.css
│   ├── package.json
│   └── tailwind.config.js
└── README.md
```

## 🎯 Usage

1. **Add Channels**: Use the Channels page to add competitor YouTube channels
2. **View Dashboard**: Check the main dashboard for overview metrics
3. **Analyze Videos**: Use the Videos page to analyze performance
4. **Track Trends**: Monitor trending keywords on the Trends page
5. **Profile Analysis**: Click on channels to view detailed profiles

## 🔒 Security & Privacy

- **Local Storage**: All data stored locally on your machine
- **No Cloud Sync**: No data sent to external servers
- **Single User**: No authentication required
- **API Quota**: Manual refresh to avoid quota issues

## 🚧 Development Roadmap

### Phase 1 (Current)
- ✅ Basic project setup
- ✅ Database schema
- ✅ API endpoints
- ✅ Frontend pages
- ✅ Basic UI components

### Phase 2 (Next)
- [ ] YouTube API integration
- [ ] Data fetching from YouTube
- [ ] Charts and visualizations
- [ ] Advanced filtering

### Phase 3 (Future)
- [ ] Export functionality
- [ ] Advanced analytics
- [ ] Performance optimizations
- [ ] Mobile responsiveness

## 🤝 Contributing

This is a personal project, but suggestions and improvements are welcome!

## 📄 License

This project is for personal use only.

## ⚠️ Disclaimer

This tool is for educational and personal use only. Please respect YouTube's Terms of Service and API usage limits. 