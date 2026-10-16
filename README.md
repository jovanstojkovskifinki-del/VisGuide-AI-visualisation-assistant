# VisGuide — AI Visualisation Assistant

VisGuide turns a spreadsheet into the clearest possible chart, then lets you refine it by simply talking to it.

You upload a CSV or Excel file. VisGuide reads it, picks the best way to display it, and explains why. Then you can type things like *"show it as a bar chart"*, *"what is the average of Age?"* or *"only show the last 5 years"* and the chart updates.

**This guide assumes no prior experience.** If you can follow instructions and copy-paste commands, you can run VisGuide.

---

## Contents

1. [What VisGuide does](#what-visguide-does)
2. [How it works](#how-it-works)
3. [Words you will see in this guide](#words-you-will-see-in-this-guide)
4. [Step 1: Install the prerequisites](#step-1-install-the-prerequisites)
5. [Step 2: Download the project](#step-2-download-the-project)
6. [Step 3: Open a terminal in the project folder](#step-3-open-a-terminal-in-the-project-folder)
7. [Step 4: Create a virtual environment and install the packages](#step-4-create-a-virtual-environment-and-install-the-packages)
8. [Step 5: Get a Groq API key](#step-5-get-a-groq-api-key)
9. [Step 6: Set up the database and start the app](#step-6-set-up-the-database-and-start-the-app)
10. [Using VisGuide](#using-visguide)
11. [Starting it again next time](#starting-it-again-next-time)
12. [Troubleshooting](#troubleshooting)
13. [Optional settings](#optional-settings)
14. [Project layout](#project-layout)
15. [Known limitations and roadmap](#known-limitations-and-roadmap)

---

## What VisGuide does

1. **Reads and profiles your file.** It works out what each column contains (numbers, categories, dates, locations, true/false values) and checks basic quality: how many rows and columns there are, and whether any rows are duplicated.
2. **Recommends a chart.** It chooses the view that best fits your data (bar, line, scatter, histogram, correlation heatmap, map) and tells you why, with a confidence score.
3. **Lets you steer it in plain English.** A chat panel can change the chart, filter or group your data, and calculate statistics: averages, medians, correlations, percentages, outliers and more.

Every number in the chat comes from your actual file, calculated with pandas (a data-analysis library). The AI is never trusted to do the maths itself, so it cannot invent figures.

## How it works

```
 Your file (.csv / .xlsx)
        │
        ▼
 ┌──────────────────────────────┐
 │  Backend (Django)            │   reads the file, detects column types,
 │                              │   picks a chart, calculates statistics
 └──────────────┬───────────────┘
                │  sends a "chart description" (not an image)
                ▼
 ┌──────────────────────────────┐
 │  Frontend (web page + Plotly)│   draws the chart in your browser
 └──────────────┬───────────────┘
                │  your chat message
                ▼
 ┌──────────────────────────────┐
 │  AI model (via Groq)         │   decides WHAT to do, e.g. "filter, then
 │                              │   make a bar chart"; the backend then
 └──────────────────────────────┘   does the real work on your data
```

- The **backend never draws charts.** It produces a description (chart type, which columns go on which axis), and the web page draws it.
- The **AI chooses what to do; the backend does it.** If you ask for an average, the AI asks the backend to calculate it, and the backend returns the real value.
- If one AI model is busy or hits its free rate limit, VisGuide **switches to the next model automatically** and shows you which model answered. You can also pick a model yourself.

## Words you will see in this guide

| Word | Meaning |
|---|---|
| **Terminal** | A window where you type commands. On Windows it is called PowerShell; on macOS it is called Terminal. |
| **Repository ("repo")** | The project's folder of files on GitHub. |
| **Clone** | Download a copy of the repository to your computer. |
| **Virtual environment** | A private folder where this project's Python packages are installed, so they don't interfere with anything else on your computer. |
| **API key** | A secret password that lets the app use the free Groq AI service. |
| **Environment variable** | A named setting (here, `GROQ_API_KEY`) that your computer holds and programs can read. |
| **Server** | The running copy of VisGuide on your own computer. You open it in your browser. |

---

## Step 1: Install the prerequisites

You need two free programs: **Python** and **Git**. Skip any you already have.

### Python (version 3.10 or newer; 3.12 recommended)

1. Download it from <https://www.python.org/downloads/>.
2. Run the installer.
3. **Windows only: on the first installer screen, tick "Add python.exe to PATH"** before clicking *Install Now*. This is the most common thing people miss.

### Git

1. Download it from <https://git-scm.com/downloads>.
2. Run the installer and accept the default options.

### Check that both work

Open a terminal (Windows: press the Start key, type `PowerShell`, press Enter. macOS: open *Terminal*) and run:

```bash
python --version
git --version
```

Each should print a version number. On macOS and Linux, use `python3 --version` if `python` is not found, and use `python3` instead of `python` for every command in this guide.

> If you see "not recognized" or "command not found", close the terminal, open a new one and try again. If it still fails, see [Troubleshooting](#troubleshooting).

---

## Step 2: Download the project

Choose **one** of the two methods.

### Method A: Git (recommended)

In your terminal, go to the folder where you want the project to live (for example your Documents folder), then run:

```bash
cd Documents
git clone https://github.com/jovanstojkovskifinki-del/VisGuide-AI-visualisation-assistant.git
```

This creates a folder called `VisGuide-AI-visualisation-assistant`.

### Method B: Download as a ZIP (no Git needed)

1. Open <https://github.com/jovanstojkovskifinki-del/VisGuide-AI-visualisation-assistant> in your browser.
2. Click the green **Code** button, then **Download ZIP**.
3. Find the downloaded ZIP file and extract it (right-click → *Extract All* on Windows).

---

## Step 3: Open a terminal in the project folder

Every remaining command must be run **inside the folder that contains a file named `manage.py`**.

1. Open the project folder in File Explorer (Windows) or Finder (macOS).
2. **Windows shortcut:** click the address bar at the top of the window, type `powershell`, and press Enter. A terminal opens already pointing at that folder.
   **Any system:** open a terminal and use `cd` to move into the folder, for example:
   ```bash
   cd Documents/VisGuide-AI-visualisation-assistant
   ```
3. Check you are in the right place by listing the files:

   | System | Command |
   |---|---|
   | Windows PowerShell | `dir` |
   | macOS / Linux | `ls` |

   You should see `manage.py` in the list. **If you do not**, the project is probably inside another folder. Look at the list for a folder (for example `visguide`) and move into it with `cd visguide`, then list the files again until you see `manage.py`.

---

## Step 4: Create a virtual environment and install the packages

### 4.1 Create the virtual environment

```bash
python -m venv .venv
```

This creates a hidden folder called `.venv`. You only do this once.

### 4.2 Activate it

| System | Command |
|---|---|
| Windows PowerShell | `.venv\Scripts\Activate.ps1` |
| Windows Command Prompt | `.venv\Scripts\activate.bat` |
| macOS / Linux | `source .venv/bin/activate` |

When it works, your terminal line starts with **`(.venv)`**. You must activate the environment every time you open a new terminal to run VisGuide.

> **Windows PowerShell says "running scripts is disabled on this system"?** Run this once in the same window, then repeat the activate command:
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ```
> This only affects the current window and changes nothing permanently.

### 4.3 Install the packages

```bash
pip install -r requirements.txt
```

If the project has no `requirements.txt` file (you will see "No such file"), install the packages directly instead:

```bash
pip install django djangorestframework pandas openpyxl requests
```

Wait for it to finish (it can take a minute or two).

---

## Step 5: Get a Groq API key

The chat feature uses the Groq AI service, which has a free tier that is plenty for this project. You need a key to use it. Uploading a file and seeing the recommended chart works without a key, but **the chat will not answer until the key is set.**

### 5.1 Create the key

1. Go to <https://console.groq.com> and sign up or log in (email, Google or GitHub).
2. In the left-hand menu, open **API Keys** (or go directly to <https://console.groq.com/keys>).
3. Click **Create API Key**, give it any name (for example `visguide`) and submit.
4. **Copy the key straight away.** It starts with `gsk_`. Groq only shows it once; if you lose it, create a new one.

### 5.2 Give the key to the app

The app reads the key from an environment variable named `GROQ_API_KEY`. The variable must exist in the place the server is started from, and it is only read when the server starts. Pick **one** option.

**Option 1: this terminal only (quickest, good for a first try)**

Run the command in the same terminal you will use to start the server.

| Terminal | Command |
|---|---|
| Windows PowerShell | `$env:GROQ_API_KEY = "gsk_your_key_here"` |
| Windows Command Prompt | `set GROQ_API_KEY=gsk_your_key_here` |
| macOS / Linux | `export GROQ_API_KEY="gsk_your_key_here"` |

Replace `gsk_your_key_here` with your real key. The key is forgotten when you close the terminal, so repeat this each time.

**Option 2: PyCharm (if you start the server from the IDE)**

1. Open **Run → Edit Configurations…**
2. Select the configuration that runs the Django server (`manage.py runserver`).
3. In the **Environment variables** field enter: `GROQ_API_KEY=gsk_your_key_here`
   (no spaces around `=`, no quotation marks).
4. Click **Apply**, then **OK**, and restart the server from PyCharm.

This only applies to runs started from that configuration. If you use PyCharm's built-in terminal instead, use Option 1 there.

**Option 3: save it permanently**

- **Windows:** run this once:
  ```powershell
  setx GROQ_API_KEY "gsk_your_key_here"
  ```
  `setx` does not affect terminals that are already open, so **close and reopen your terminal (and PyCharm)** afterwards.
  Alternatively use the interface: Start menu → search "Edit environment variables for your account" → **New…** under *User variables* → name `GROQ_API_KEY`, value your key.
- **macOS / Linux:** add `export GROQ_API_KEY="gsk_your_key_here"` to the end of `~/.bashrc` (or `~/.zshrc`), then run `source ~/.bashrc` (or `source ~/.zshrc`).

### 5.3 Check that the key is set

In the same terminal, with the virtual environment active, run:

```bash
python -c "import os; print('key is set' if os.environ.get('GROQ_API_KEY') else 'key is NOT set')"
```

It should print `key is set`.

**Keep the key secret.** Never put it in a file you upload to GitHub. If it ever leaks, delete it on the API Keys page and create a new one.

---

## Step 6: Set up the database and start the app

### 6.1 Create the database tables (once)

```bash
python manage.py migrate
```

You will see a list of lines ending in `OK`. You only need to do this the first time, and again if the project is updated with new database changes.

### 6.2 Start the server

```bash
python manage.py runserver
```

When it is running you will see something like:

```
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

### 6.3 Open VisGuide

Open your browser and go to **<http://127.0.0.1:8000/>**.

Leave the terminal window open while you use the app. To stop the server, click on the terminal and press **Ctrl + C**.

---

## Using VisGuide

### 1. Upload a file

Drag a `.csv` or `.xlsx` file (up to 50 MB) onto the upload box on the left, or click the box to browse for one. A progress line shows what VisGuide is doing: reading the file, typing the columns, choosing a view, building the chart.

### 2. Read the summary on the left

The **Readout** panel shows the number of rows and columns, the number of duplicate rows, and every column with a colour-coded label for its detected type:

| Colour | Type |
|---|---|
| Blue-green | Numeric |
| Purple | Categorical (labels, names, groups) |
| Amber | Date / time |
| Green | True/false, or a latitude / longitude |

### 3. See the recommended chart

The right-hand panel shows the chart VisGuide picked, a short explanation of why, and a **confidence dial** showing how sure it is. The chip row under the chart shows the current view (for example *View: Bar chart*) and any active filters.

### 4. Change things by chatting

Type in the **Ask VisGuide** box under the chart and press **Enter** (or click **Send**). The chart updates, and a short flash confirms the change. Not sure what to type? Click one of the suggestion buttons shown when the chat is empty.

**Change the chart**
- *Make it a bar chart*
- *Show it as a scatter plot with Age on the x axis and Salary on the y axis*
- *Show the correlation heatmap*

**Group and summarise**
- *Group by Region and show the average Sales*
- *How many rows are there for each Category?*

**Filter the data**
- *Only show rows where Country is Germany*
- *Show entries from the last 5 years*
- *Filter Age between 20 and 30*

**Ask for statistics** (calculated from your real data)
- *What is the average of Age?* (also: median, mode, sum, minimum, maximum)
- *What is the standard deviation of Price?*
- *Which columns are most correlated?*
- *What percentage of rows are "High"?*
- *Are there any outliers in Salary?*
- *How many missing values are in Income?*

**General questions**
- *What columns does this dataset have?*
- *Why did you pick this chart?*

### 5. Manage filters

Every active filter appears as a chip under the chart. Click the **×** on a chip to remove just that filter, or **Clear all** to remove them all. These buttons act instantly and do not use the AI.

### 6. Choose an AI model (optional)

The dropdown in the chat header is set to **Auto (recommended)**. In Auto mode VisGuide uses the best available model and switches automatically if one is busy. A small label such as `via Groq · GPT-OSS 120B` shows which model answered. You can choose a specific model from the dropdown; models that have reached their free limit are greyed out with a countdown until they are available again.

### 7. Look at the raw data

Click **View raw data** below the chat to see the first 100 rows of what the chart is currently showing.

### 8. Start over

Click **clear** next to the file name (top left) to remove the dataset and upload a different one.

### What the chat cannot do

- It cannot look up individual rows ("show me the row with the median value").
- It only groups by one column at a time.
- It only changes how your data is displayed; it never modifies your original file.

---

## Starting it again next time

You only install things once. Each time you want to use VisGuide:

1. Open a terminal in the project folder (the one with `manage.py`). See [Step 3](#step-3-open-a-terminal-in-the-project-folder).
2. Activate the virtual environment (`(.venv)` should appear):
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
   - macOS / Linux: `source .venv/bin/activate`
3. Set the API key again if you used Option 1 in Step 5 (skip this if you saved it permanently or use PyCharm's setting).
4. Start the server: `python manage.py runserver`
5. Open <http://127.0.0.1:8000/>.

To get the latest version of the project later, run `git pull` in the project folder, then `pip install -r requirements.txt` and `python manage.py migrate` again.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `python` or `pip` is "not recognized" / "command not found" | Python is not installed or not on your PATH. Reinstall Python and tick **Add python.exe to PATH** (Windows). On macOS/Linux use `python3` and `pip3`. Open a **new** terminal afterwards. |
| `git` is "not recognized" | Install Git (Step 1), open a new terminal, or use the ZIP download method instead. |
| PowerShell: "running scripts is disabled on this system" | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again. Or use Command Prompt with `.venv\Scripts\activate.bat`. |
| `can't open file ... manage.py` / `No such file` | You are not in the folder that contains `manage.py`. See Step 3. |
| `ModuleNotFoundError: No module named 'django'` (or `pandas`, etc.) | The virtual environment is not active, or the packages are not installed. Activate it (Step 4.2) and run the install command again (Step 4.3). |
| `no such table` error in the page or log | The database was not set up. Run `python manage.py migrate`. |
| `Error: That port is already in use` | Another program is using port 8000. Start on a different one: `python manage.py runserver 8001`, then open <http://127.0.0.1:8001/>. |
| Page is blank after uploading | Reload the page and upload again. If it persists, look at the terminal running the server for a red error message. |
| Upload is rejected | Only `.csv` and `.xlsx` files are supported. |
| Chat says `GROQ_API_KEY environment variable is not set` | The server was started somewhere the variable doesn't exist. Set it (Step 5.2) and **restart the server**: a running server never notices a newly set variable. |
| Variable set with `setx` but still "not set" | `setx` only affects terminals opened afterwards. Close and reopen your terminal or PyCharm. |
| `401` or "Invalid API Key" in the server terminal | The key was copied incorrectly (missing characters, extra spaces or quotes) or was deleted. Create a new key and set it again. |
| Chat says every model is "cooling down" | You hit the free rate limit. Wait about a minute and try again. |
| Server terminal shows `AI recommendation failed, falling back to TABLE` | The optional AI chart-recommendation engine could not reach its model. The app still works. See [Optional settings](#optional-settings). |
| The chat gives an odd answer | Rephrase with the exact column names from the Readout panel, for example *average of Age* rather than *how old are people*. |

---

## Optional settings

| Setting | What it does |
|---|---|
| `RECOMMENDATION_ENGINE = "ai"` in your Django settings file | Uses an AI model, instead of the built-in rule-based engine, to choose the first chart. The default is rule-based and needs no key. If you turn this on, make sure the engine is configured for Groq (or that a local Ollama server is running), otherwise it falls back to a plain table. |
| A local [Ollama](https://ollama.com) server on port 11434 | Used as a last-resort fallback model for the chat if the Groq models are unavailable. Not required. |

---

## Project layout

```
apps/
├── datasets/          Upload and parsing of CSV / Excel files
├── analysis/          Column-type detection and data profiling
├── recommendations/   Chooses the best chart type
├── visualizations/    Builds the chart description sent to the browser
├── chat/              AI chat: tool-calling, real statistics, model fallback
└── core/              Shared enums and interfaces
config/                Django project settings and URLs
index.html             The web page (HTML, CSS and JavaScript in one file)
```

The code follows Clean Architecture: business logic lives in domain and application layers and is kept out of the web views.

**Technology:** Python, Django, Django REST Framework, pandas, Plotly (in the browser), Groq-hosted language models.

**Chat API (for developers):**

| Method and path | Purpose |
|---|---|
| `POST /api/datasets/<id>/messages/` | Send a chat message; returns the reply, updated chart description, and which model answered |
| `POST /api/datasets/<id>/apply-command/` | Apply a button action (such as removing a filter) directly, without the AI |
| `GET /api/models/` | Availability of each AI model |

---

## Known limitations and roadmap

**Known limitations**
- Chat history is stored per dataset, not per user (there are no accounts yet).
- Model cool-down tracking is held in memory, so it resets when the server restarts.
- Grouping works on one column at a time.
- There is no automated test suite yet.

**Roadmap**
- PDF and textbook visualisation (concept extraction, knowledge graphs)
- A 3D visualisation module
- Audio visualisation
- A vector database so the assistant can answer questions about uploaded documents
- Multi-user collaborative chat (needs user accounts first)
