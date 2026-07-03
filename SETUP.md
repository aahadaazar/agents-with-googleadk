# Setup Guide

*Complete these steps once before opening any lesson notebook.*

Where commands differ by platform, both are shown. `gcloud`, `uv run`, and `uv sync` work identically on all platforms once installed.

---

## Prerequisites

Before starting, make sure you have:

- A Google account with access to Google Cloud
- Basic Python knowledge (functions, async/await, package managers)
- Comfort with a terminal / command line
- VS Code (recommended) or any Jupyter-compatible editor

---

## Step 1 — Install Google Cloud CLI

**macOS / Linux**

```bash
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
```

**Windows (PowerShell)**

Download and run the interactive installer from the [official install page](https://cloud.google.com/sdk/docs/install#windows). It adds `gcloud` to your PATH automatically.

Alternatively, with winget:

```powershell
winget install Google.CloudSDK
```

**Verify the install (all platforms)**

```bash
gcloud --version
```

**Authenticate**

```bash
gcloud auth login
gcloud auth application-default login
```

The second command sets up **Application Default Credentials (ADC)**. This is how all code in this course authenticates — no API keys, no service account JSON files.

---

## Step 2 — GCP Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (or select an existing one)
3. Note your **Project ID** — this is the short identifier, not the display name
4. Set it as your default:
   ```bash
   gcloud config set project YOUR_PROJECT_ID
   ```

---

## Step 3 — Enable APIs

```bash
# Required for all lessons
gcloud services enable aiplatform.googleapis.com

# Required for Lesson 03 only
gcloud services enable discoveryengine.googleapis.com
```

Or enable them manually in the GCP Console under **APIs & Services → Library**.

---

## Step 4 — Install uv

**macOS / Linux**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell)**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Verify (all platforms)**

```bash
uv --version
```

---

## Step 5 — Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/google-adk-course
cd google-adk-course
```

---

## Step 6 — Install dependencies and register kernel

All lessons share a single environment defined at the repo root.

```bash
uv sync
uv run python -m ipykernel install --user --name agents-with-googleadk
```

Open any lesson notebook in VS Code and select the `agents-with-googleadk` kernel.

Copy `.env.example` to `.env`:

**macOS / Linux**

```bash
cp .env.example .env
```

**Windows (PowerShell)**

```powershell
Copy-Item .env.example .env
```

Then open `.env` and fill in your values. At minimum you need:

```
GOOGLE_CLOUD_PROJECT=your-actual-project-id
GOOGLE_CLOUD_LOCATION=global
GOOGLE_GENAI_USE_VERTEXAI=1
```

`GOOGLE_GENAI_USE_VERTEXAI=1` is required — it tells ADK to authenticate via Vertex AI using your ADC credentials instead of expecting a Gemini API key.

---

## Step 7 — Vertex AI Search setup (Lesson 03 only)

Skip this until you reach Lesson 03.

1. In the GCP Console, navigate to **Vertex AI → Search**
2. Click **New data store** → choose **Cloud Storage** or **Upload files** → select **Unstructured documents**
3. Name the data store and note the **Data Store ID** — you will put this in your `.env`
4. Once the data store is created, upload the three documents from `lesson_03/assets/`:
   - `incident-runbook-INC-0041.txt`
   - `meridian-infra-overview.txt`
   - `ai-ops-policy.txt`
5. Wait for indexing to complete before running the Lesson 03 notebook

---

## Troubleshooting

**ADC not configured**
Run `gcloud auth application-default login` and follow the browser flow.

**`GOOGLE_CLOUD_PROJECT` not set**
Check the `.env` file at the repo root. Copy `.env.example` to `.env` and fill in your Project ID.

**Kernel not found in VS Code**
Re-run `uv run python -m ipykernel install --user --name agents-with-googleadk` and reload the VS Code window.

**`gcloud` not found after install on Windows**
Close and reopen your terminal. If still missing, add the Google Cloud SDK `bin` directory to your PATH manually (the installer shows you the path).

**403 PERMISSION_DENIED or 404 model not found on Vertex AI**
Make sure `GOOGLE_GENAI_USE_VERTEXAI=1` is in your `.env`. Then go to [console.cloud.google.com/vertex-ai](https://console.cloud.google.com/vertex-ai) with your project selected and confirm the service is active — first-time access sometimes requires accepting terms before model calls succeed.

**Vertex AI Search permission denied**
Ensure your ADC account has the `Discovery Engine Editor` role on the project.
