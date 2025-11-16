SPENCER – Your Voice-Controlled AI Automation Assistant
Spencer (Voice-Controlled Assistant) is a Python-powered, voice-interactive AI agent that listens to your commands, understands what you want, and performs tasks for you — fully hands-free.

You talk. Spencer does the work.

It can:

🔍 Search the web

📝 Create text files

🌐 Generate simple websites

🖼️ Create AI images

🗣️ Talk back using ElevenLabs voice synthesis

⚙️ Execute custom automation tools

Spencer is built to be practical — not a fictional assistant — but a real tool that helps with daily tasks, coding, content creation, and automation.

📁 Environment Variables (.env)
Create a .env file and add:

ELEVENLABS_API_KEY=your_api_key_here
AGENT_ID=your_agent_id_here
✔️ Make sure your ElevenLabs Agent is configured ✔️ Add all required tools to the agent in your ElevenLabs dashboard

📦 Installation
Install dependencies:

Bash

pip install -r requirements.txt
Includes:

elevenlabs

python-dotenv

requests

beautifulsoup4

tool modules for automation

▶️ Run the Assistant
Start Spencer:

Bash

python main.py
Spencer will begin listening, responding, and executing tasks through real-time ElevenLabs voice streaming.

🛠️ What Spencer Can Do
🗣️ Voice Interaction
Speak naturally. Spencer listens and responds with high-quality ElevenLabs speech.

🧩 Task Execution Tools
Web Search: Ask something — Spencer searches online and gives you the results.

File Creation: Tell Spencer to create notes, summaries, or documents.

Website Generator: Have Spencer build simple HTML sites on command.

Image Generator: Describe an image and Spencer generates it instantly.

Custom Tools: Extend the tools folder with your own scripts.