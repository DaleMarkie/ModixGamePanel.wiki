🧩 Modix Game Panel Wiki (Linux)

Welcome to the Modix Game Panel setup guide for Linux systems. Follow the steps below to get everything up and running.


🚀 Installation Guide

1️⃣ Update System
sudo apt update
sudo apt install git -y

2️⃣ Clone Repository
git clone https://github.com/DaleMarkie/ModixGamePanel.git
cd ModixGamePanel

3️⃣ Install Frontend Dependencies
npm install

4️⃣ Install Backend (Python) Dependencies
pip3 install fastapi uvicorn requests apscheduler sse-starlette pyjwt

5️⃣ Run the Project
npm run dev

🌐 Access the Panel

Once everything is running:

🖥️ Frontend: http://localhost:3000/
⚙️ Backend API: http://localhost:2010/

📝 Notes
Make sure you have Node.js and Python 3 installed.
Recommended to use a virtual environment for Python dependencies.
Ports 3000 and 2010 must be available.

Official support will be provided here by the DEV. https://discord.gg/C8VvaMvQzq