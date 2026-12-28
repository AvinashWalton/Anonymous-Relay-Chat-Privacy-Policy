# 🌍 Anonymous Relay Chat

**Connect. Chat. Stay Anonymous.**

Anonymous Relay Chat is a Telegram bot that connects random people worldwide for anonymous one-to-one conversations without sharing their Telegram usernames or phone numbers with each other.

## ✨ Features

- 🌍 Random Stranger Matching
- 💬 Anonymous Text Messaging
- 🔄 Find a New Chat Partner
- 🛑 End Conversations Anytime
- ⚡ Fast Message Relay
- 🗄️ SQLite Database
- 🔐 Privacy-Focused Design

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Backend Development |
| aiogram 3 | Telegram Bot Framework |
| SQLite | Database |
| aiosqlite | Asynchronous Database Operations |
| python-dotenv | Environment Configuration |

## 📁 Project Structure

```text
anonymous-chat-bot/
│
├── venv/               # Virtual Environment
├── bot.py              # Main Bot Application
├── database.py         # Database Operations
├── .env                # Environment Variables
├── .gitignore          # Git Ignore Configuration
├── requirements.txt    # Python Dependencies
└── README.md           # Project Documentation
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd anonymous-chat-bot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```powershell
.\venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
BOT_TOKEN=YOUR_TELEGRAM_BOT_TOKEN
```

Replace `YOUR_TELEGRAM_BOT_TOKEN` with your actual token obtained from Telegram's official [@BotFather](https://t.me/BotFather).

**Important:** Never publish your bot token or upload your `.env` file to GitHub.

### 6. Run the Bot

```bash
python bot.py
```

If everything is configured correctly, you should see:

```text
Anonymous Relay Chat Bot is running...
```

Your bot is now running!

## 🤖 Available Bot Commands

| Command | Description |
|---|---|
| `/start` | Register and start the bot |
| `/find` | Find a random stranger |
| `/next` | Find another stranger |
| `/stop` | End the current conversation |
| `/help` | Display help information |

## 💬 How to Use

1. Open the Telegram bot.
2. Send `/start` to register.
3. Send `/find` to search for a random person.
4. Once matched, start sending text messages.
5. Use `/next` to switch to another conversation.
6. Use `/stop` to end your conversation.

**Note:** Finding another person requires at least one other user to be waiting in the matchmaking queue.

## 🗄️ Database

The project uses SQLite to store basic user and matchmaking information.

### Users Table

| Column | Description |
|---|---|
| telegram_id | Unique Telegram User ID |
| state | Current user state |
| partner_id | Connected user's Telegram ID |
| waiting_since | Queue entry timestamp |

### User States

- `idle` – Not currently searching or chatting.
- `waiting` – Waiting for a chat partner.
- `chatting` – Connected with another user.

## 🔒 Privacy & Security

Anonymous Relay Chat is designed to prevent chat partners from directly seeing each other's Telegram usernames and phone numbers.

However:

- The bot processes Telegram user IDs to manage connections.
- Messages pass through the bot and are not end-to-end encrypted.
- The bot operator may have access to message content.
- Never share passwords, financial information, or sensitive personal details.
- Do not use the service for harassment, spam, or illegal activities.

## 🚧 Development Roadmap

The following features are planned for future releases:

- [ ] Photo, Video and Document Relay
- [ ] Voice Message and Sticker Support
- [ ] Message Editing and Deletion Synchronization
- [ ] User Reporting System
- [ ] User Blocking System
- [ ] Anti-Spam Protection
- [ ] Rate Limiting
- [ ] Language-Based Matching
- [ ] Country-Based Matching
- [ ] Admin Dashboard
- [ ] PostgreSQL Integration
- [ ] Redis Queue Management
- [ ] Docker Deployment
- [ ] Cloud Hosting

## 🌐 Deployment

Currently, the bot runs using Telegram Long Polling.

For continuous 24/7 availability, deployment to a suitable cloud hosting platform is required.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

If you want to improve this project:

1. Fork the repository.
2. Create a new feature branch.
3. Make your changes.
4. Submit a Pull Request.

## 📜 License

This project is currently under development. A formal open-source license has not yet been selected.

## 👨‍💻 Developer

**Anonymous Relay Chat**

Built with Python and Telegram Bot API.

**Project Goal:** Connecting people worldwide through anonymous communication.

---

*Meet strangers. Share ideas. Stay anonymous.* 🌍
