# Bootcamp Chatbot Agent

A conversational AI agent designed to assist users during coding bootcamps. It provides answers, guidance, and resources for programming-related queries, integrating both backend and frontend components for a seamless chat experience.

## Features
- Natural language understanding and response generation
- Modular backend and frontend architecture
- Easy integration and extensibility
- Real-time chat interface
- Customizable agent logic

## Technical Information
- **Programming Language:** Python 3.11+
- **Frameworks/Libraries:**
  - Standard Python libraries
  - (Add any specific libraries used in `requirements.txt`)
- **Backend:** Handles chat logic, API endpoints, and agent orchestration (see `src/backend.py`)
- **Frontend:** Provides a user interface for chat interactions (see `src/frontend.py`)
- **Agent Logic:** Implements conversational intelligence and response generation (see `src/agent.py`)
- **Configuration:** Project dependencies managed via `requirements.txt` and `pyproject.toml`
- **Environment:** Recommended to use a Python virtual environment

## Project Structure
```
main.py                # Entry point for running the application
pyproject.toml         # Project metadata and dependencies
requirements.txt       # Python package requirements
uv.lock                # Dependency lock file
src/
    __init__.py        # Package initialization
    agent.py           # Core chatbot agent logic
    backend.py         # Backend server and API logic
    frontend.py        # Frontend interface logic
    __pycache__/       # Compiled Python files
```

## Installation
1. **Clone the repository:**
   ```zsh
   git clone https://github.com/Abubakar0011/Streamlit-chatbot-with-search.git
   cd Bootcamp_chatbot_agent
   ```
2. **Create a virtual environment (recommended):**
   ```zsh
   python3 -m venv venv
   source venv/bin/activate
   ```
3. **Install dependencies:**
   ```zsh
   pip install -r requirements.txt
   ```

## Usage
Run the main application:
```zsh
python main.py
```

## Configuration
- Edit `src/agent.py` to customize the chatbot's behavior.
- Backend and frontend logic can be modified in `src/backend.py` and `src/frontend.py` respectively.

## Contributing
Pull requests and suggestions are welcome! Please open an issue to discuss changes before submitting a PR.

## License
This project is licensed under the MIT License.

## Contact
For questions or support, contact Abubakar at abubakarsaddiq2024@uop.edu.pk
