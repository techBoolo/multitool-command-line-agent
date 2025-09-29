# LangChain Multi-Tool Agent with Ollama

This project is a command-line agent built with LangChain that uses a locally running Ollama model (e.g., Llama 3) to answer questions. The agent is equipped with a set of tools that allow it to perform actions beyond simple text generation, such as fetching the current time or performing calculations.

## Features

- **Local First**: Runs entirely on your machine using Ollama, ensuring privacy and zero API costs.
- **Tool-Enabled**: The agent can use a variety of tools to answer questions.
- **Extensible**: Easily add new custom tools by defining a Python function and adding it to the tool list.
- **Command-Line Interface**: Interact with the agent directly from your terminal.

### Included Tools

- `get_current_time`: Retrieves the current system date and time.
- `calculate_square_root`: Calculates the square root of a given number.
- `count_letters_in_word`: Counts the number of letters in a word.

## Prerequisites

- Python 3.8+
- Ollama installed and running.
- An Ollama model pulled, for example: `ollama pull llama3`

## Installation

1.  **Clone the repository:**
    ```sh
    git clone <your-repository-url>
    cd <repository-directory>
    ```

2.  **Create and activate a virtual environment (recommended):**
    ```sh
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required dependencies:**
    ```sh
    pip install -r requirements.txt
    ```

4.  **Set up your environment:**
    Create a `.env` file in the root of the project and specify the Ollama model you want to use. If this file is omitted, the agent will default to `llama3`.
    ```env
    OLLAMA_MODEL=llama3
    ```

## Usage

Run the agent from the command line by passing your question as an argument. Make sure your Ollama application is running in the background.

### Examples

```sh
# Ask for the time
python main.py "What is the current date and time?"

# Ask for a calculation
python main.py "What is the square root of 144?"

# Ask to count letters
python main.py "How many letters are in the word 'extraordinary'?"

# Search from wikipedia
python main.py "what is langchain?"
```
