🧠 AIVA – Your Voice-Controlled AI Automation Assistant

AIVA (AI Voice Assistant) is a Python-powered, voice-interactive AI agent that listens to your commands, understands what you want, and performs tasks for you — fully hands-free.

You talk.
AIVA does the work.

It can:

🔍 Search the web

📝 Create text files

🌐 Generate simple websites

🖼️ Create AI images

🗣️ Talk back using ElevenLabs voice synthesis

⚙️ Execute custom automation tools

AIVA is built to be practical — not a fictional assistant — but a real tool that helps with daily tasks, coding, content creation, and automation.

📁 Environment Variables (.env)

Create a .env file and add:

ELEVENLABS_API_KEY=your_api_key_here
AGENT_ID=your_agent_id_here


✔️ Make sure your ElevenLabs Agent is configured
✔️ Add all required tools to the agent in your ElevenLabs dashboard

📦 Installation

Install dependencies:

pip install -r requirements.txt


Includes:

elevenlabs

python-dotenv

requests

beautifulsoup4

tool modules for automation

▶️ Run the Assistant

Start AIVA:

python main.py


AIVA will begin listening, responding, and executing tasks through real-time ElevenLabs voice streaming.

🛠️ What AIVA Can Do
🗣️ Voice Interaction

Speak naturally. AIVA listens and responds with high-quality ElevenLabs speech.

🧩 Task Execution Tools

• Web Search
Ask something — AIVA searches online and gives you the results.

• File Creation
Tell AIVA to create notes, summaries, or documents.

• Website Generator
Have AIVA build simple HTML sites on command.

• Image Generator
Describe an image and AIVA generates it instantly.

• Custom Tools
Extend the tools folder with your own scripts.

🧩 Project Structure (Example)
├── main.py
├── tools/
│   ├── web_search.py
│   ├── file_creator.py
│   ├── image_generator.py
│   └── website_builder.py
├── requirements.txt
└── .env

🚀 Summary

AIVA is a practical, voice-controlled AI automation system powered by Python and ElevenLabs.
You can talk to it like a normal assistant, give it commands, and it performs real tasks — creating files, generating images, searching the web, building sites, and more.

Just say the word.