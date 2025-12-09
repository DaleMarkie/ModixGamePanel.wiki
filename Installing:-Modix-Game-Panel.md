💠 Modix Game Panel: Installation Guide
📦 Download Modix

🡒 Go to the official GitHub release page
https://github.com/DaleMarkie/ModixGamePanel

Download the latest Modix.zip file.
Right-click the ZIP
Extract it to:

C:/Users/<YourUser>/thefolderhere/
✅ Do not run from Downloads or Desktop

⚙️ Install Requirements

Make sure you have:

🟢 Node.js v18+
🐍 Python 3.10+
📦 pip (comes with Python)

You can check versions with:

node -v
python --version

⚡ Install Modix Dependencies

Open Command Prompt inside:
C:/Users/<YourUser>/Modix/

Then run:
npm install

Next, install backend dependencies:

pip install fastapi uvicorn psutil httpx sse_starlette requests passlib

💻 Start Modix

After everything installs, run:

npm run dev

This will:

🖥️ Start the React frontend
⚙️ Start the FastAPI backend
💻 Launch the Modix desktop app automatically

🚀 Launch Normally Next Time

Once setup is done, you can open Modix with:

npm run dev

🧰 Common Fixes
Missing module: Run npm install or pip install <module>reinstall
Backend not running: Restart Modix
💠 Modix Game Panel: Installation Guide
