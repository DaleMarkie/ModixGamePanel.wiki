🚀 Modix Game Panel — Installation Guide

⚡ Quick Start (Linux / ChromeOS / Debian)

1. Clone the project
git clone https://github.com/DaleMarkie/ModixGamePanel.git
→ This downloads the project from GitHub onto your computer.

cd ModixGamePanel
→ This moves you into the project folder so you can run commands inside it.

npm run setup
→ This installs EVERYTHING automatically:
Frontend dependencies (Next.js)
Python virtual environment (venv)
Backend libraries (FastAPI, etc.)
Checks that the backend can actually import and run
npm run dev

→ This starts the actual project:
Frontend (website UI) runs on: http://localhost:3000
Backend API runs on: http://localhost:2010

2. Run automatic setup

This installs everything (frontend + backend + Python environment):

npm run setup

- ✔ Installs Node modules
- ✔ Creates Python virtual environment
- ✔ Installs FastAPI backend dependencies
- ✔ Verifies backend imports

3. Start the project (DEV MODE)

- npm run dev

This will start both services automatically:

- 🌐 Frontend: http://localhost:3000/
- ⚙️ Backend API: http://localhost:2010/ Start the project (DEV MODE)

Check versions:

node -v
python3 --version
npm -v

🧹 Clean reinstall (if something breaks)

If anything gets corrupted:

- rm -rf node_modules venv
- npm install
- npm run setup
- npm run dev

❗ Common Fixes

Backend not starting

Make sure setup completed:

npm run setup

- Port already in use
- lsof -i :2010
- kill -9 <PID>

💡 Notes

-First setup may take 1–3 minutes
- Backend auto-reloads on file changes
- Designed for Linux + ChromeOS environments

🟢 Done

After setup, you only ever need:

npm run dev