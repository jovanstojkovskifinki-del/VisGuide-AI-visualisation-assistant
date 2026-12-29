<div align="center">
  <a href="#english"><b>🇬🇧 English</b></a> | <a href="#македонски"><b>🇲🇰 Македонски</b></a>
</div>

---

<a name="english"></a>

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
git clone [https://github.com/jovanstojkovskifinki-del/VisGuide-AI-visualisation-assistant.git](https://github.com/jovanstojkovskifinki-del/VisGuide-AI-visualisation-assistant.git)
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
Starting development server at [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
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

---
---

<div align="center">
  <a href="#english"><b>🇬🇧 English</b></a> | <a href="#македонски"><b>🇲🇰 Македонски</b></a>
</div>

<a name="македонски"></a>

# VisGuide — AI Асистент за визуелизација

VisGuide ја претвора табелата во најјасниот можен графикон, а потоа ви овозможува да го доработувате едноставно преку разговор со него.

Прикачувате CSV или Excel датотека. VisGuide ја чита, го избира најдобриот начин за приказ и објаснува зошто. Потоа можете да пишувате работи како *„show it as a bar chart“*, *„what is the average of Age?“* или *„only show the last 5 years“* и графиконот се ажурира.

**Овој водич не претпоставува никакво претходно искуство.** Ако можете да следите упатства и да копирате/залепите команди, можете да го стартувате VisGuide.

---

## Содржина

1. [Што прави VisGuide](#што-прави-visguide)
2. [Како работи](#како-работи)
3. [Поими што ќе ги видите во овој водич](#поими-што-ќе-ги-видите-во-овој-водич)
4. [Чекор 1: Инсталирајте ги предусловите](#чекор-1-инсталирајте-ги-предусловите)
5. [Чекор 2: Преземете го проектот](#чекор-2-преземете-го-проектот)
6. [Чекор 3: Отворете терминал во папката на проектот](#чекор-3-отворете-терминал-во-папката-на-проектот)
7. [Чекор 4: Креирајте virtual environment и инсталирајте ги пакетите](#чекор-4-креирајте-virtual-environment-и-инсталирајте-ги-пакетите)
8. [Чекор 5: Земете Groq API клуч](#чекор-5-земете-groq-api-клуч)
9. [Чекор 6: Поставете ја базата на податоци и стартувајте ја апликацијата](#чекор-6-поставете-ја-базата-на-податоци-и-стартувајте-ја-апликацијата)
10. [Користење на VisGuide](#користење-на-visguide)
11. [Повторно стартување следниот пат](#повторно-стартување-следниот-пат)
12. [Решавање проблеми](#решавање-проблеми)
13. [Опционални поставки](#опционални-поставки)
14. [Структура на проектот](#структура-на-проектот)
15. [Познати ограничувања и план за развој](#познати-ограничувања-и-план-за-развој)

---

## Што прави VisGuide

1. **Ја чита и профилира вашата датотека.** Одредува што содржи секоја колона (броеви, категории, датуми, локации, точно/неточно вредности) и го проверува основниот квалитет: колку редови и колони има и дали има дупликат редови.
2. **Препорачува графикон.** Го избира приказот што најдобро одговара на вашите податоци (bar, line, scatter, histogram, correlation heatmap, map) и ви кажува зошто, со оценка за сигурност (confidence score).
3. **Ви овозможува да го управувате на обичен англиски јазик.** Панелот за разговор (chat) може да го смени графиконот, да ги филтрира или групира вашите податоци и да пресметува статистики: просеци, медијани, корелации, проценти, отстапувања (outliers) и друго.

Секој број во разговорот доаѓа од вашата вистинска датотека, пресметан со pandas (библиотека за анализа на податоци). На AI никогаш не му се верува сам да ја прави математиката, па затоа не може да измислува бројки.

## Како работи

```
 Вашата датотека (.csv / .xlsx)
        │
        ▼
 ┌──────────────────────────────┐
 │  Backend (Django)            │   ја чита датотеката, ги препознава типовите колони,
 │                              │   бира графикон, пресметува статистики
 └──────────────┬───────────────┘
                │  испраќа „опис на графикон“ (не слика)
                ▼
 ┌──────────────────────────────┐
 │  Frontend (web page + Plotly)│   го црта графиконот во вашиот прелистувач
 └──────────────┬───────────────┘
                │  вашата порака во chat
                ▼
 ┌──────────────────────────────┐
 │  AI model (via Groq)         │   одлучува ШТО да направи, на пр. „филтрирај, па
 │                              │   направи bar chart“; потоа backend-от
 └──────────────────────────────┘   ја врши вистинската работа врз вашите податоци
```

- **Backend-от никогаш не црта графикони.** Тој создава опис (тип на графикон, кои колони одат на која оска), а веб-страницата го црта.
- **AI бира што да направи; backend-от го прави тоа.** Ако побарате просек, AI бара од backend-от да го пресмета, а backend-от ја враќа вистинската вредност.
- Ако еден AI модел е зафатен или го достигне бесплатниот лимит, VisGuide **автоматски се префрла на следниот модел** и ви покажува кој модел одговорил. Можете и сами да изберете модел.

## Поими што ќе ги видите во овој водич

| Поим | Значење |
|---|---|
| **Terminal** | Прозорец каде што пишувате команди. На Windows се вика PowerShell; на macOS се вика Terminal. |
| **Repository („repo“)** | Папката со датотеки на проектот на GitHub. |
| **Clone** | Преземање копија од repository-то на вашиот компјутер. |
| **Virtual environment** | Приватна папка каде што се инсталирани Python пакетите за овој проект, за да не им пречат на други работи на вашиот компјутер. |
| **API key** | Тајна лозинка што ѝ овозможува на апликацијата да го користи бесплатниот Groq AI сервис. |
| **Environment variable** | Именувана поставка (овде, `GROQ_API_KEY`) што ја чува вашиот компјутер и програмите можат да ја прочитаат. |
| **Server** | Активираната копија на VisGuide на вашиот компјутер. Ја отворате во вашиот прелистувач. |

---

## Чекор 1: Инсталирајте ги предусловите

Ви требаат две бесплатни програми: **Python** и **Git**. Прескокнете ги ако веќе ги имате.

### Python (верзија 3.10 или понова; се препорачува 3.12)

1. Преземете го од <https://www.python.org/downloads/>.
2. Стартувајте го инсталаторот.
3. **Само за Windows: на првиот екран од инсталаторот, штиклирајте „Add python.exe to PATH“** пред да кликнете *Install Now*. Ова е најчестото нешто што луѓето го пропуштаат.

### Git

1. Преземете го од <https://git-scm.com/downloads>.
2. Стартувајте го инсталаторот и прифатете ги стандардните опции.

### Проверете дали двете работат

Отворете терминал (Windows: притиснете го копчето Start, напишете `PowerShell`, притиснете Enter. macOS: отворете *Terminal*) и извршете:

```bash
python --version
git --version
```

Секоја команда треба да испечати број на верзија. На macOS и Linux, користете `python3 --version` ако `python` не е пронајден, и користете `python3` наместо `python` за секоја команда во овој водич.

> Ако видите „not recognized“ или „command not found“, затворете го терминалот, отворете нов и обидете се повторно. Ако сè уште не успева, погледнете во [Решавање проблеми](#решавање-проблеми).

---

## Чекор 2: Преземете го проектот

Изберете **еден** од двата методи.

### Метод A: Git (препорачано)

Во вашиот терминал, одете во папката каде што сакате да биде проектот (на пример вашата папка Documents), потоа извршете:

```bash
cd Documents
git clone [https://github.com/jovanstojkovskifinki-del/VisGuide-AI-visualisation-assistant.git](https://github.com/jovanstojkovskifinki-del/VisGuide-AI-visualisation-assistant.git)
```

Ова креира папка наречена `VisGuide-AI-visualisation-assistant`.

### Метод B: Преземете како ZIP (не е потребен Git)

1. Отворете <https://github.com/jovanstojkovskifinki-del/VisGuide-AI-visualisation-assistant> во вашиот прелистувач.
2. Кликнете на зеленото копче **Code**, потоа **Download ZIP**.
3. Најдете ја преземената ZIP датотека и отпакувајте ја (десен клик → *Extract All* на Windows).

---

## Чекор 3: Отворете терминал во папката на проектот

Сите преостанати команди мора да се извршат **во папката што ја содржи датотеката `manage.py`**.

1. Отворете ја папката на проектот во File Explorer (Windows) или Finder (macOS).
2. **Кратенка за Windows:** кликнете на лентата со адресата на врвот од прозорецот, напишете `powershell` и притиснете Enter. Ќе се отвори терминал веќе насочен кон таа папка.
   **Кој било систем:** отворете терминал и користете `cd` за да влезете во папката, на пример:
   ```bash
   cd Documents/VisGuide-AI-visualisation-assistant
   ```
3. Проверете дали сте на вистинското место со прикажување на датотеките:

   | Систем | Команда |
   |---|---|
   | Windows PowerShell | `dir` |
   | macOS / Linux | `ls` |

   Треба да ја видите `manage.py` во листата. **Ако не ја гледате**, проектот веројатно е во друга папка. Побарајте папка во листата (на пример `visguide`) и влезете во неа со `cd visguide`, потоа повторно излистајте ги датотеките додека не ја видите `manage.py`.

---

## Чекор 4: Креирајте virtual environment и инсталирајте ги пакетите

### 4.1 Креирајте го virtual environment-от

```bash
python -m venv .venv
```

Ова креира скриена папка наречена `.venv`. Ова го правите само еднаш.

### 4.2 Активирајте го

| Систем | Команда |
|---|---|
| Windows PowerShell | `.venv\Scripts\Activate.ps1` |
| Windows Command Prompt | `.venv\Scripts\activate.bat` |
| macOS / Linux | `source .venv/bin/activate` |

Кога ќе проработи, редот во терминалот почнува со **`(.venv)`**. Мора да го активирате опкружувањето секогаш кога отворате нов терминал за да го стартувате VisGuide.

> **Windows PowerShell вели „running scripts is disabled on this system“?** Извршете го ова еднаш во истиот прозорец, потоа повторете ја командата за активирање:
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ```
> Ова влијае само на тековниот прозорец и не менува ништо трајно.

### 4.3 Инсталирајте ги пакетите

```bash
pip install -r requirements.txt
```

Ако проектот нема датотека `requirements.txt` (ќе видите „No such file“), инсталирајте ги пакетите директно:

```bash
pip install django djangorestframework pandas openpyxl requests
```

Почекајте да заврши (може да трае минута или две).

---

## Чекор 5: Земете Groq API клуч

Функцијата за разговор (chat) го користи Groq AI сервисот, кој има бесплатен пакет што е сосема доволен за овој проект. Потребен ви е клуч за да го користите. Прикачувањето датотека и гледањето на препорачаниот графикон работи без клуч, но **разговорот нема да одговара додека не се постави клучот.**

### 5.1 Креирајте го клучот

1. Одете на <https://console.groq.com> и регистрирајте се или најавете се (е-пошта, Google или GitHub).
2. Во левото мени, отворете **API Keys** (или одете директно на <https://console.groq.com/keys>).
3. Кликнете **Create API Key**, дајте му кое било име (на пример `visguide`) и потврдете.
4. **Копирајте го клучот веднаш.** Почнува со `gsk_`. Groq го прикажува само еднаш; ако го изгубите, креирајте нов.

### 5.2 Дајте ѝ го клучот на апликацијата

Апликацијата го чита клучот од environment variable именувана `GROQ_API_KEY`. Променливата мора да постои на местото од каде што се стартува серверот и се чита само кога серверот се стартува. Изберете **една** опција.

**Опција 1: само за овој терминал (најбрзо, добро за прв обид)**

Извршете ја командата во истиот терминал што ќе го користите за стартување на серверот.

| Терминал | Команда |
|---|---|
| Windows PowerShell | `$env:GROQ_API_KEY = "gsk_your_key_here"` |
| Windows Command Prompt | `set GROQ_API_KEY=gsk_your_key_here` |
| macOS / Linux | `export GROQ_API_KEY="gsk_your_key_here"` |

Заменете го `gsk_your_key_here` со вашиот вистински клуч. Клучот се заборава кога ќе го затворите терминалот, па повторувајте го ова секој пат.

**Опција 2: PyCharm (ако го стартувате серверот од IDE)**

1. Отворете **Run → Edit Configurations…**
2. Изберете ја конфигурацијата што го стартува Django серверот (`manage.py runserver`).
3. Во полето **Environment variables** внесете: `GROQ_API_KEY=gsk_your_key_here`
   (без празни места околу `=`, без наводници).
4. Кликнете **Apply**, потоа **OK**, и рестартирајте го серверот од PyCharm.

Ова важи само за стартувања од таа конфигурација. Ако го користите вградениот терминал на PyCharm, користете Опција 1 таму.

**Опција 3: зачувајте го трајно**

- **Windows:** извршете го ова еднаш:
  ```powershell
  setx GROQ_API_KEY "gsk_your_key_here"
  ```
  `setx` не влијае на терминалите што се веќе отворени, затоа **затворете го и повторно отворете го терминалот (и PyCharm)** потоа.
  Алтернативно, користете го интерфејсот: менито Start → побарајте „Edit environment variables for your account“ → **New…** под *User variables* → име `GROQ_API_KEY`, вредност вашиот клуч.
- **macOS / Linux:** додајте `export GROQ_API_KEY="gsk_your_key_here"` на крајот од `~/.bashrc` (или `~/.zshrc`), потоа извршете `source ~/.bashrc` (или `source ~/.zshrc`).

### 5.3 Проверете дали клучот е поставен

Во истиот терминал, со активиран virtual environment, извршете:

```bash
python -c "import os; print('key is set' if os.environ.get('GROQ_API_KEY') else 'key is NOT set')"
```

Треба да испечати `key is set`.

**Чувајте го клучот во тајност.** Никогаш не го ставајте во датотека што ја прикачувате на GitHub. Ако некогаш истече, избришете го на страницата API Keys и креирајте нов.

---

## Чекор 6: Поставете ја базата на податоци и стартувајте ја апликацијата

### 6.1 Креирајте ги табелите во базата (еднаш)

```bash
python manage.py migrate
```

Ќе видите листа на редови што завршуваат со `OK`. Ова треба да го направите само првиот пат, и повторно ако проектот се ажурира со нови промени во базата.

### 6.2 Стартувајте го серверот

```bash
python manage.py runserver
```

Кога работи, ќе видите нешто вакво:

```
Starting development server at [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
Quit the server with CTRL-BREAK.
```

### 6.3 Отворете го VisGuide

Отворете го вашиот прелистувач и одете на **<http://127.0.0.1:8000/>**.

Оставете го прозорецот од терминалот отворен додека ја користите апликацијата. За да го запрете серверот, кликнете на терминалот и притиснете **Ctrl + C**.

---

## Користење на VisGuide

### 1. Прикачете датотека

Повлечете `.csv` или `.xlsx` датотека (до 50 MB) во полето за прикачување на левата страна, или кликнете на полето за да изберете. Линијата за напредок покажува што прави VisGuide: ја чита датотеката, ги препознава типовите колони, бира приказ, го гради графиконот.

### 2. Прочитајте го резимето од левата страна

Панелот **Readout** го покажува бројот на редови и колони, бројот на дупликат редови и секоја колона со ознака во боја за нејзиниот препознаен тип:

| Боја | Тип |
|---|---|
| Сино-зелена | Бројчена (Numeric) |
| Виолетова | Категоријална (ознаки, имиња, групи) |
| Килибарна | Датум / време |
| Зелена | Точно/неточно, или географска ширина / должина |

### 3. Видете го препорачаниот графикон

Десниот панел го покажува графиконот што го избрал VisGuide, кратко објаснување зошто и **бројчаник за сигурност (confidence dial)** што покажува колку е сигурен. Редот со ознаки (chips) под графиконот го покажува тековниот приказ (на пример *View: Bar chart*) и сите активни филтри.

### 4. Менувајте работи преку разговор

Напишете во полето **Ask VisGuide** под графиконот и притиснете **Enter** (или кликнете **Send**). Графиконот се ажурира, а кратко известување ја потврдува промената. Не сте сигурни што да напишете? Кликнете на некое од копчињата со предлози што се појавуваат кога разговорот е празен.

**Променете го графиконот**
- *Make it a bar chart*
- *Show it as a scatter plot with Age on the x axis and Salary on the y axis*
- *Show the correlation heatmap*

**Групирајте и сумирајте**
- *Group by Region and show the average Sales*
- *How many rows are there for each Category?*

**Филтрирајте ги податоците**
- *Only show rows where Country is Germany*
- *Show entries from the last 5 years*
- *Filter Age between 20 and 30*

**Побарајте статистики** (пресметани од вашите вистински податоци)
- *What is the average of Age?* (исто така: median, mode, sum, minimum, maximum)
- *What is the standard deviation of Price?*
- *Which columns are most correlated?*
- *What percentage of rows are "High"?*
- *Are there any outliers in Salary?*
- *How many missing values are in Income?*

**Општи прашања**
- *What columns does this dataset have?*
- *Why did you pick this chart?*

### 5. Управувајте со филтри

Секој активен филтер се појавува како ознака (chip) под графиконот. Кликнете на **×** на ознаката за да го отстраните само тој филтер, или **Clear all** за да ги отстраните сите. Овие копчиња дејствуваат веднаш и не го користат AI.

### 6. Изберете AI модел (опционално)

Паѓачкото мени во заглавието на разговорот е поставено на **Auto (recommended)**. Во режимот Auto, VisGuide го користи најдобриот достапен модел и автоматски се префрла ако некој е зафатен. Мала ознака како `via Groq · GPT-OSS 120B` покажува кој модел одговорил. Можете да изберете специфичен модел од менито; моделите што го достигнале бесплатниот лимит се затемнети со одбројување додека не станат повторно достапни.

### 7. Погледнете ги суровите податоци

Кликнете **View raw data** под разговорот за да ги видите првите 100 редови од она што моментално го прикажува графиконот.

### 8. Почнете одново

Кликнете **clear** до името на датотеката (горе лево) за да го отстраните множеството податоци и да прикачите друго.

### Што не може да прави разговорот

- Не може да бара поединечни редови („show me the row with the median value“).
- Групира само по една колона истовремено.
- Менува само како се прикажуваат вашите податоци; никогаш не ја менува вашата оригинална датотека.

---

## Повторно стартување следниот пат

Сè инсталирате само еднаш. Секој пат кога сакате да го користите VisGuide:

1. Отворете терминал во папката на проектот (онаа со `manage.py`). Видете [Чекор 3](#чекор-3-отворете-терминал-во-папката-на-проектот).
2. Активирајте го virtual environment-от (треба да се појави `(.venv)`):
   - Windows PowerShell: `.venv\Scripts\Activate.ps1`
   - macOS / Linux: `source .venv/bin/activate`
3. Поставете го API клучот повторно ако користевте Опција 1 во Чекор 5 (прескокнете го ова ако го зачувавте трајно или ја користите поставката на PyCharm).
4. Стартувајте го серверот: `python manage.py runserver`
5. Отворете <http://127.0.0.1:8000/>.

За да ја добиете најновата верзија на проектот подоцна, извршете `git pull` во папката на проектот, потоа повторно `pip install -r requirements.txt` и `python manage.py migrate`.

---

## Решавање проблеми

| Проблем | Решение |
|---|---|
| `python` или `pip` е „not recognized“ / „command not found“ | Python не е инсталиран или не е во вашиот PATH. Преинсталирајте го Python и штиклирајте **Add python.exe to PATH** (Windows). На macOS/Linux користете `python3` и `pip3`. Отворете **нов** терминал потоа. |
| `git` е „not recognized“ | Инсталирајте Git (Чекор 1), отворете нов терминал или користете го методот со преземање ZIP. |
| PowerShell: „running scripts is disabled on this system“ | Извршете `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, потоа активирајте повторно. Или користете Command Prompt со `.venv\Scripts\activate.bat`. |
| `can't open file ... manage.py` / `No such file` | Не сте во папката што ја содржи `manage.py`. Видете Чекор 3. |
| `ModuleNotFoundError: No module named 'django'` (или `pandas`, итн.) | Virtual environment-от не е активен или пакетите не се инсталирани. Активирајте го (Чекор 4.2) и повторно извршете ја командата за инсталација (Чекор 4.3). |
| Грешка `no such table` на страницата или во логот | Базата на податоци не е поставена. Извршете `python manage.py migrate`. |
| `Error: That port is already in use` | Друга програма ја користи портата 8000. Стартувајте на друга: `python manage.py runserver 8001`, потоа отворете <http://127.0.0.1:8001/>. |
| Страницата е празна по прикачувањето | Освежете ја страницата и прикачете повторно. Ако продолжи, погледнете во терминалот каде што работи серверот за црвена порака за грешка. |
| Прикачувањето е одбиено | Поддржани се само `.csv` и `.xlsx` датотеки. |
| Разговорот вели `GROQ_API_KEY environment variable is not set` | Серверот е стартуван некаде каде што променливата не постои. Поставете ја (Чекор 5.2) и **рестартирајте го серверот**: активен сервер никогаш не забележува новопоставена променлива. |
| Променливата е поставена со `setx`, но сè уште е „not set“ | `setx` влијае само на терминалите отворени потоа. Затворете го и повторно отворете го терминалот или PyCharm. |
| `401` или „Invalid API Key“ во терминалот на серверот | Клучот е погрешно копиран (недостасуваат знаци, вишок празни места или наводници) или е избришан. Креирајте нов клуч и поставете го повторно. |
| Разговорот вели дека секој модел е „cooling down“ | Го достигнавте бесплатниот лимит. Почекајте околу една минута и обидете се повторно. |
| Терминалот на серверот покажува `AI recommendation failed, falling back to TABLE` | Опционалниот AI мотор за препорака на графикони не можеше да допре до својот модел. Апликацијата сè уште работи. Видете [Опционални поставки](#опционални-поставки). |
| Разговорот дава чуден одговор | Преформулирајте со точните имиња на колоните од панелот Readout, на пример *average of Age* наместо *how old are people*. |

---

## Опционални поставки

| Поставка | Што прави |
|---|---|
| `RECOMMENDATION_ENGINE = "ai"` во вашата Django датотека за поставки | Користи AI модел, наместо вградениот мотор базиран на правила, за да го избере првиот графикон. Стандардно е базиран на правила и не бара клуч. Ако го вклучите ова, проверете дали моторот е конфигуриран за Groq (или дали работи локален Ollama сервер), во спротивно се враќа на обична табела. |
| Локален [Ollama](https://ollama.com) сервер на порта 11434 | Се користи како последна резерва (fallback) за разговорот ако моделите на Groq не се достапни. Не е задолжително. |

---

## Структура на проектот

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

Кодот ја следи архитектурата Clean Architecture: бизнис логиката се наоѓа во слоевите domain и application и е надвор од веб-приказите (views).

**Технологија:** Python, Django, Django REST Framework, pandas, Plotly (во прелистувачот), јазични модели хостирани на Groq.

**Chat API (за програмери):**

| Метод и патека | Намена |
|---|---|
| `POST /api/datasets/<id>/messages/` | Испраќа порака во chat; го враќа одговорот, ажурираниот опис на графиконот и кој модел одговорил |
| `POST /api/datasets/<id>/apply-command/` | Применува акција од копче (како отстранување филтер) директно, без AI |
| `GET /api/models/` | Достапност на секој AI модел |

---

## Познати ограничувања и план за развој

**Познати ограничувања**
- Историјата на разговорот се чува по множество податоци, не по корисник (сè уште нема кориснички сметки).
- Следењето на „cool-down“ на моделите се чува во меморија, па се ресетира кога серверот ќе се рестартира.
- Групирањето работи на една колона истовремено.
- Сè уште нема автоматски тест-пакет (automated test suite).

**План за развој (Roadmap)**
- Визуелизација на PDF и учебници (извлекување концепти, knowledge graphs)
- Модул за 3D визуелизација
- Аудио визуелизација
- Векторска база на податоци за асистентот да може да одговара на прашања за прикачени документи
- Колаборативен разговор за повеќе корисници (прво се потребни кориснички сметки)
