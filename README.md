# Fivos AI Chat App

An AI-powered SQL assistant that translates natural language questions into SQL queries using **LangChain**, **Ollama**, and **TinyLlama** — featuring a **C# WinForms GUI** frontend and a **FastAPI** backend.

---

## Project Structure
```
Fivos-AI-Chat-App/
│
├── FastAPI/                     # Python backend
│   ├── FastAPIapp.py
│   ├── venv/                    # Virtual environment (auto-used by script)
│   └── requirements.txt
│
├── GUI/                         # WinForms frontend
│   └── FivosChatbotGUI/
│       └── bin/Debug/FivosChatbotGUI.exe
│
├── SQLiteDB/
│   └── thrombosis_prediction/thrombosis_prediction.sqlite
│
└── Launch_FivosAI.bat           # One-click launcher
```

---

## One-Click Launch (Recommended)

### Step 1️ — Install Ollama
1. [Download Ollama](https://ollama.ai/download) and install it.  
2. Open a terminal and run:
   ```bash
   ollama pull tinyllama
   ```
   This downloads the TinyLlama model for local use.

---

### Step 2 — Ensure Python, Pip, and Git is Installed
1. Make sure you have **Python 3.10+** installed. You can download it from [python.org](https://www.python.org/downloads/).
2. Ensure **pip** is installed (usually comes with Python).
3. Install **Git** from [git-scm.com](https://git-scm.com/downloads).

---

### Step 3 — Clone the Repository
Clone this repository to your local machine:
```bash
git clone https://github.com/Prince123/Fivos-AI-Chat-App.git
```

---

### Step 4 — Create Virtual Environment and Install all Dependencies

1. Navigate to the `FastAPI` directory.
2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
3. Activate the virtual environment:
   ```bash
   venv\Scripts\activate
   ```
4. Install all required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

---

### Step 5 — Launch the Entire App
Just double-click:  
 **`Launch_FivosAI.bat`**

This will automatically:
- Start **Ollama** (if it isn’t already running)
- Pull the **TinyLlama** model (if not present)
- Run the **FastAPI backend**
- Launch the **C# GUI**

**Everything runs automatically** — no path edits, no manual activation, no separate terminals needed.  
The script detects its own folder and runs all components relative to it.

---

## Developer Setup (Manual Run)

If you prefer to run components manually or modify code:

### Backend (FastAPI)
I recommend a virtual environment for Python dependencies. To set it up manually:

```bash
cd FastAPI
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn FastAPIapp:app --reload
```

FastAPI will start at  
 **http://127.0.0.1:8000**

---

### Frontend (GUI)
1. Open `GUI/FivosChatbotGUI/FivosChatbotGUI.sln` in Visual Studio.  
2. Ensure **.NET Framework 4.8** is installed.  
3. Add **Newtonsoft.Json** from NuGet if not already installed.  
4. Build and run the solution, or launch directly via:
   ```
   GUI/FivosChatbotGUI/bin/Debug/FivosChatbotGUI.exe
   ```

---

## How It Works

1. The **user** types a natural language question in the GUI.  
2. The **GUI** sends it to the **FastAPI** backend.  
3. The backend uses **TinyLlama** (via Ollama) to translate the request into SQL.  
4. The query runs on the **SQLite** database.  
5. The backend sends the SQL and summarized results back to the GUI.

---

## Example Interaction

**User:**  
> Show all patients from Patient table

**Generated SQL:**  
```sql
SELECT * FROM Patient;
```

**Summary:**  
> Here are all the patients from the patient table.

---

## Tech Stack

- **Backend:** Python, FastAPI, LangChain, TinyLlama, Ollama  
- **Frontend:** C# (.NET WinForms), Newtonsoft.Json  
- **Database:** SQLite  
- **Automation:** Windows Batch Script (`Launch_FivosAI.bat`)
    