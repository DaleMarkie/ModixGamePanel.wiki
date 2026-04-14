🧩 Modix Game Panel Wiki (Linux)

Welcome to the Modix Game Panel setup guide for Linux systems. Follow the steps below to get everything up and running.

🐧 Requirements

- Node.js (v18+ recommended)
- Python 3
- pip3
- Git

🚀 Installation Guide

1️⃣ Update System
- sudo apt update
- sudo apt install git -y

2️⃣ Clone Repository
- git clone https://github.com/DaleMarkie/ModixGamePanel.git
- cd ModixGamePanel

3️⃣ Install Frontend Dependencies
- npm install

4️⃣ Install Backend (Python) Dependencies
- pip3 install fastapi uvicorn requests apscheduler sse-starlette pyjwt

5️⃣ Run the Project
- npm run dev

🌐 Access the Panel

- Once everything is running:

- 🖥️ Frontend: http://localhost:3000/
- ⚙️ Backend API: http://localhost:2010/

📝 Notes

- This guide is for Linux (Ubuntu/Debian-based systems)
Recommended to use a Python virtual environment
Make sure ports 3000 and 2010 are not in use

Official support will be provided here by the DEV. https://discord.gg/C8VvaMvQzq