# Ai-Chat
python code creates Ai chat...✨️
Project idea : AI-Powered Smart Assistant (Llama 3)
Project explanation : A smart Web Ai chat application that uses Large Language Models (LLMs) to process text and provide instant and accurate answers
Project benefit: This Web Ai chat Application helps users get quick answers and summarize ideas using artificial intelligence techniques with GROQ
Tech Stack : 
-Frontend: Streamlit (user interface)
-AI Engine: LangChain (for linking code processes)
-LLM Model: Groq (Llama 3.1 8B) (mastermind)
-Language: Python (core programming language)
(🚀 Setup & Installation1) 
1-(Prerequisites) :
-Install Python 3.10 or higher.
-Get a free API Key from Groq Cloud Console.
2-(Environment Setup) :
🔹 For Windows 
(UsersRun these commands in your PowerShell or Command Prompt):
----------------------------------------------------------------
# Create project folder and enter it
mkdir ai_chat_app; cd ai_chat_app

# Create a virtual environment
python -m venv venv

# Activate the virtual environment
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
.\venv\Scripts\Activate.ps1
----------------------------------------------------------------
🔹 For macOS / Linux 
(UsersRun these commands in your Terminal):
----------------------------------------------------------------
# Create project folder and enter it
mkdir ai_chat_app && cd ai_chat_app

# Create a virtual environment
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate
----------------------------------------------------------------
3-(Install Dependencies & Run):
Once the virtual environment is activated (you see (venv) in your terminal), run:
----------------------------------------------------------------
# Install required libraries
pip install streamlit langchain-groq

# Launch the application
streamlit run app.py
