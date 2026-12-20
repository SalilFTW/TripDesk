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
