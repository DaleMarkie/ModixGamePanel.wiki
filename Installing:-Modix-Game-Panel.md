🧩 Modix Game Panel Wiki

Welcome to the Modix Game Panel setup guide. Follow the steps below to get everything up and running.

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