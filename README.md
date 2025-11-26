# 🏥 Multi-Tool Medical Agent

This project implements an intelligent **Multi-Tool AI Agent** capable of bridging the gap between structured medical datasets and real-time web knowledge. Built using **LangChain**, **Groq (Llama-3)**, and the **Tavily API**, the agent intelligently routes user queries to either a SQL database (for statistical analysis) or a Web Search tool (for general medical information).

## 🚀 Key Features

* **🧠 Intelligent Routing:** The agent analyzes the user's intent and automatically decides whether to query the internal database or search the web.
* **📊 Database Interaction:** Converts raw CSV datasets (Heart Disease, Diabetes, Cancer) into SQLite databases and executes complex SQL queries to extract statistical insights.
* **🌐 Real-Time Web Search:** Utilizes the Tavily Search API to fetch up-to-date medical definitions, symptoms, and treatments.
* **🛠️ Self-Correction Mechanism:** If a generated SQL query fails, the agent attempts to debug and correct the query logic automatically.

## 📂 Project Structure

```text
Medical_Agent_Project/
│
├── data/                   # Source CSV datasets
│   ├── heart.csv
│   ├── cancer.csv
│   └── diabetes.csv
│
├── databases/              # Generated SQLite databases
│   ├── heart_disease.db
│   ├── cancer.db
│   └── diabetes.db
│
├── create_db.py            # Script to convert CSVs to SQLite DBs
├── main.py                 # Main application logic (AI Agent)
├── .env                    # Environment variables (API Keys)
├── venv/                   # Virtual Environment
└── README.md               # Project 

```
# 🛠 Prerequisites
Ensure you have the following before running the project:

Python 3.10+

Groq API Key (for LLM inference)

Tavily API Key (for Web Search capability)

# ⚙ Installation & Setup
Follow these steps to set up the project locally in VS Code.

1. Create and Activate Virtual Environment
It is strictly recommended to use a virtual environment to avoid version conflicts.
```

# Create virtual environment
python -m venv venv

# Activate the environment (Windows)
.\venv\Scripts\activate

# Activate the environment (Mac/Linux)
source venv/bin/activate
2. Install Dependencies
Run the following commands to install the necessary libraries.

```

# Standard installation
```
pip install pandas langchain langchain-groq langchain-community tavily-python sqlalchemy python-dotenv
```
Note: If you face version errors, use this command to force a clean install:
```
pip install --upgrade --force-reinstall --no-cache-dir langchain langchain-community langchain-core langchain-groq tavily-python
```
3. Configure API Keys
Create a file named .env in the root directory and add your API key
```
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```
4. Initialize Databases
Run the database creation script to convert the CSV files into SQLite databases:

```
python create_db.py
```
Expected Output: Messages confirming that heart_disease.db, cancer.db, and diabetes.db have been created in the databases/ folder.

▶ Usage
Start the AI Agent by running the main script:
```
python main.py
```
Once the agent is ready, you will see the prompt: 👨‍⚕ Medical AI Agent is Ready!. You can now ask questions.

# 🧪 Example Test Queries
Use these questions to test if the agent is correctly switching between Database Tools and Web Search.

## 📊 Database Queries (Statistics & Numbers)
These questions trigger the SQL Tools.

"How many patients are there in the heart disease database?"

"What is the maximum age of a patient in the heart database?"

"What is the average glucose level of patients in the diabetes database?"

"How many patients have a BMI greater than 40 in the diabetes dataset?"

"Count the total number of records in the cancer database."

## 🌐 Web Search Queries (General Knowledge)
These questions trigger the Tavily Web Search Tool.

"What are the early symptoms of lung cancer?"

"How can I reduce the risk of heart disease naturally?"

"Explain the difference between Type 1 and Type 2 diabetes."

# 🔧 Troubleshooting Common Errors
If you encounter ImportError or create_tool_calling_agent errors, run this exact command inside your virtual environment
```

pip install --upgrade --force-reinstall langchain==0.1.20 langchain-community==0.0.38 langchain-core==0.1.52 langchain-groq tavily-python python-dotenv
```
# 👤 Author Info
Name: Tasnia Washim 

Email:tasniabdk3@gmail.com