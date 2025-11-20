Event Registration Portal — Fullstack (Option B - Professional)
===============================================================

Contents:
- backend/            Express + Mongoose server
- frontend/           Static site (your existing HTML/CSS) updated to use /api endpoints
- package.json        top-level, run `npm install` then `npm run dev`
- .env.example        copy to .env and edit MONGO_URI if needed

Quick start (local):
1. Install Node.js (v16+ recommended).
2. In the project root:
   npm install
3. Ensure MongoDB is running locally, or set MONGO_URI in a .env file.
4. Start server:
   npm run dev
5. Open http://localhost:4000/index.html

Notes:
- The backend exposes REST endpoints at /api/events, /api/register, /api/speakers, /api/schedule.
- For quick seeding, you can POST the JSON files in backend/ or use MongoDB import.

Files of interest:
- backend/server.js
- backend/models/*.js
- backend/controllers/*.js
- backend/routes/*.js
- frontend/*.html + frontend/scripts/*.js

This package was generated for your assignment. Good luck!
