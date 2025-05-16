# 🛠️ Installation & Setup Guide

Welcome! This guide will help you install and run `gcp-ops-bot` locally, so you can start monitoring your Google Cloud environment and even chat with it using natural language via Google GenAI.

---

## ✅ Requirements

Make sure the following are installed on your machine:

- Python **3.8+**
- [Google Cloud SDK (`gcloud`)](https://cloud.google.com/sdk/docs/install)
- Git

---

## 1. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/Retailogists/gcp-ops-bot.git
cd gcp-ops-bot
```

---

## 2. Create and Activate a Virtual Environment

### On macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### On Windows

```bash
python -m venv venv
venv\Scripts\activate
```

---

## 3. Install Dependencies

With your virtual environment activated, install the Python packages:

```bash
pip install -r requirements.txt
```

---

## 4. Create Your `.env` File

This file holds your config values (GenAI key, project ID, region, etc.).

Copy the template and fill in your values:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
GENAI_API_KEY=your_genai_api_key  # Optional if not using GenAI features
GCP_PROJECT_NUMBER=123456789012
GCP_PROJECT_ID=your-project-id
GCP_REGION=us-central1
GCP_ZONE=us-central1-a
```

> 💡 If you're not using GenAI, you can leave the `GENAI_API_KEY` empty.

---

## 5. Authenticate with Google Cloud

This bot uses **Application Default Credentials (ADC)** to authenticate with GCP APIs.

### Option A: Personal credentials (recommended for local development)

```bash
gcloud auth application-default login
```

### Option B: Service account key (e.g. for CI/CD or production)

Generate and download a JSON key for your service account.

Then set the environment variable:

#### On macOS / Linux:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/your/key.json"
```

#### On Windows:

```cmd
set GOOGLE_APPLICATION_CREDENTIALS=C:\path\to\your\key.json
```

> Ensure the service account has the required IAM roles. See [Authentication & Permissions](./Authentication-&-Permissions) for details.

---

## 6. Run the Bot

Start the interactive monitoring bot:

```bash
python main.py
```

You’ll see:

```
GCP Monitoring Bot started. Type 'q', 'quit', or 'exit' to stop.
--------------------------------------------------
User :>
```

You can now enter natural language queries like:

```
List all custom service accounts in my project
```

---

## 🧪 First-Time Test

To verify that everything is working, run:

```bash
python main.py
```

And enter:

```
List VMs in us-central1-a
```

✅ If you get a valid response — you're all set!

---

## 🔗 Next Steps

- [Usage Guide](./Usage-Guide): Learn how to use the bot with real prompts and examples.
- [Authentication & Permissions](./Authentication-&-Permissions): Make sure your credentials and roles are correct.
- [Contributing](./Contributing): Want to improve this project? Here's how to get started.

---

Need help? [Open an issue](https://github.com/Retailogists/gcp-ops-bot/issues) — we’re happy to help!