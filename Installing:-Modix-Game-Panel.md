💠 Modix Game Panel — Installation Guide
📥 Download Modix

- Download the latest Modix.zip release.
- Right-click the ZIP → Extract All
- Extract it to a permanent folder, for example:

C:/Users/<YourUser>/Modix/

⚠️ Do NOT run Modix from Desktop or Downloads.
It must be in a stable folder or it will break.

==

⚙️ Requirements

Make sure you have the following installed:

- 🟢 Node.js v18+
- 🐍 Python 3.10+
- 📦 pip (included with Python)

Check versions:

node -v
python --version

===

Open Command Prompt inside your Modix folder:

C:/Users/<YourUser>/Modix/

- Install frontend dependencies:
npm install

- Install backend dependencies:
pip install fastapi uvicorn psutil httpx sse_starlette requests passlib


===

💻 Start Modix

- Once everything is installed, start Modix with:

npm run dev


This will:

- 🖥️ Start the React frontend
- ⚙️ Start the FastAPI backend
- 🚀 Launch the Modix desktop window automatically

===

🚀 Launching Modix Later

To run Modix anytime after installation, just use:

npm run dev