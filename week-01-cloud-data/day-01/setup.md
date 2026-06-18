Awesome! Seeing the empty `jerjel/aiml_curriculum` repository makes this concrete. This repo will serve as your production proof-of-work portfolio over the next 60 days.

Let’s lock in our operational framework and push our very first commit.

---

## 🛠️ Your Environment & Directory Setup

Before running code, let's establish a clean, production-grade folder structure inside your repository. Run the following commands in your local terminal inside your cloned directory:

```bash
# Create your foundational directory structure
mkdir -p week-01-cloud-data/day-01
mkdir secrets

# Ensure you don't accidentally push credential files to GitHub
echo "secrets/" >> .gitignore
echo ".env" >> .gitignore
echo "__pycache__/" >> .gitignore
echo ".pytest_cache/" >> .gitignore

```

---

## 📅 Day 1 Check-In

### 1. The Daily Micro-Lecture: Application Default Credentials & The GCP Cloud SDK

To interface with enterprise-grade Google services (like Cloud Storage, BigQuery, and the Gemini Enterprise Platform via Vertex AI), your local Python runtime needs a secure authentication handshake with Google Cloud.

Instead of hardcoding highly vulnerable raw JSON credential keys into your scripts, Google utilizes **Application Default Credentials (ADC)**. ADC automatically looks for authentication tokens via predefined local environment variables or paths.

#### 🛠️ Setting up your Local GCP Environment:

1. Make sure you have installed the **[Google Cloud CLI](https://cloud.google.com/sdk/docs/install)** on your local computer.
2. Initialize and authenticate your terminal using your Google account:
```bash
gcloud init

```


3. Generate your local Application Default Credentials (ADC) file:
```bash
gcloud auth application-default login

```


*This command spins up a browser window, authenticates your developer identity, and saves a secure OAuth2 token inside a local hidden directory on your system. Libraries like `google-cloud-storage` or `google-genai` will automatically read this token without any code-level configuration.*

---

### 2. The Standup Challenge

Let's verify your Python environment is set up correctly for the new, unified canonical SDK framework (`google-genai`). Install the package first:

```bash
pip install google-genai

```

**Your Challenge:** Below is an intentional piece of broken code that relies on legacy, completely deprecated library conventions from old Google SDK versions.

```python
# FIXME: This code relies on a deprecated SDK pattern.
# Refactor this snippet using the modern, canonical google-genai SDK 
# to initialize a client targeting the Gemini Enterprise Platform (Vertex AI).

import google.generativeai as legacy_genai

legacy_genai.configure(api_key="MY_KEY")
model = legacy_genai.GenerativeModel('gemini-1.5-flash')
print("Initialized legacy model!")

```

#### How to answer:

Refactor this code in your reply. Eliminate the deprecated `configure` setup and explicitly initialize the new unified `Client` to target the **Gemini Enterprise Platform** endpoints (previously known as Vertex AI) using your Cloud parameters (`project='your-gcp-project-id'` and `location='us-central1'`).

Once you pass this challenge, I will give you your first main coding project for Day 1!