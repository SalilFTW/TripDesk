"# TripDesk" 
An AI-powered Multi-Agent Travel Planner built using a hierarchical agent architecture. The system consists of a Supervisor Agent that coordinates four specialized agents: Flight Planner, Hotel Planner, Itinerary Planner, and Response Agent. Together, these agents automate travel research, find suitable flights and accommodations

## how to run?

1. Create a virtual enb
```bash
conda create -n Tripdesk python = 3.11 -y
```
2. Activate env
``` bash
conda activate
```

3. Install requirements
``` bash
conda pip install -r requirement.txt
```


## How to Run?

### 1. Create Virtual Environment
bash
uv venv --python 3.11


### 2. Activate Virtual Environment

*Windows (PowerShell):*
bash
.venv\Scripts\activate


*Linux / macOS:*
bash
source .venv/bin/activate


### 3. Install Dependencies
bash
uv pip install -r requirements.txt


### 4. Run the Project
bash
python main.py


### Alternative: Add Dependencies Using UV

If you are setting up the project from scratch, you can install dependencies individually:

bash
uv add langchain langgraph langchain-groq python-dotenv pydantic


To ensure the project uses Python 3.11, initialize it with:

bash
uv init --python 3.11


## Errors & Fixes

### 1. `.env` Variable Name & Syntax Errors
- **Error 1 (`python-dotenv` parse failure):**
  `python-dotenv could not parse statement starting at line 4`
  - **Cause:** Line 4 in `.env` had a space in the variable name (`DEFAULT_ORIGIN IATA="DEL"`) instead of an underscore.
  - **Fix:** Renamed it to `DEFAULT_ORIGIN_IATA="DEL"`.

- **Error 2 (`ValueError: DATABASE_URL is missing`):**
  `ValueError: DATABASE_URL is missing. Please add your Render PostgreSQL External Database URL to .env`
  - **Cause:** `backend.py` (`get_database_url()`) reads `os.getenv("DATABASE_URL")`, but `.env` defined the connection string under `postgress_externalDB_URL`.
  - **Fix:** Renamed `postgress_externalDB_URL` to `DATABASE_URL` in `.env`.
