# RealEstate AI Demo

Functional MVP for AI-powered real estate marketing product demonstration.

## 🚀 How to run it

### 1. Backend
```bash
cd backend
npm install
npm start
```
Backend will run: http://localhost:3001

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```
Frontend will run: http://localhost:5173

---

## ✨Features

### Complete Workflow:
1. **Upload photos** and property details
2. **Simulated AI Generation**:
- Long description for real estate portals
- Short description for social media
- 3 copy variations (Instagram, Facebook, TikTok)
- Email marketing ready to send
- Optimized hashtags
3. **Automatic Scheduling**:
- Day 1: Photos + New Listing
- Day 3: Video/Reel
- Day 5: Open House
- Day 10: Price Update
4. **Visual Preview** of how it will look on:
- Instagram
- Facebook
- TikTok
- Twitter/X
- Real Estate Portals
5. **Publish** (simulated) directly to social media

---

## 📁 Project Structure

```
DemoRealState/
├── backend/
│   ├── routes/
│   │   ├── properties.js   # Upload and property management
│   │   ├── content.js      # AI content generation
│   │   └── schedule.js     # Publication schedule
│   ├── services/
│   │   ├── contentGenerator.js  # Content templates
│   │   └── scheduler.js        # Scheduling logic
│   ├── uploads/             # Images uploaded
│   └── server.js           # Entry point
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── PropertyForm.jsx     # upload form
    │   │   ├── GeneratedContent.jsx # AI Content
    │   │   ├── ScheduleTimeline.jsx # Visual timeline
    │   │   └── SocialPreview.jsx     # Social Network previews
    │   ├── App.jsx          # Main component
    │   └── main.jsx         # Entry point
    └── index.html
```

---

## 🎯 For Your Sales Demo

During the call, you can show:

1. **The Form** - how the agent uploads photos and data in 30 seconds
2. **The Generation** - the AI's "thinking" process as it creates all the content
3. **The Content** - generated descriptions, copy, and email marketing materials
4. **The Calendar** - a visual timeline of staggered posts
5. **The Previews** - how it will look on each social network
6. **The Post** - a "post now" button and a preview of the status change

---

## 🔧 Technologies

- **Backend**: Node.js + Express
- **Frontend**: React + Vite + Tailwind CSS
- **APIs**: Mocked (ready to connect OpenAI/Claude when you have the keys)
