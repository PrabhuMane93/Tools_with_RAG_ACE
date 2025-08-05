# Offline Tool Testing with LangChain & LLMs

## Overview

This project tests how certain **LangChain-integrated tools** can be used in an offline or minimal-internet environment. It uses `LangChain`, `OpenAI`, and a variety of tools (like YouTube Search, Wikipedia Search, etc.) with a focus on tool wrappers that **don't depend on real-time online queries**.

---

## Key Features

- ✅ Tests LangChain tools like:
  - `YouTubeSearchTool`
  - `WikipediaQueryRun`
  - `StackExchangeAPIWrapper`
  - `DuckDuckGoSearchResults` (commented)
- 🔍 Uses LangChain agents and chains to test tool behaviors with and without chat history
- 🧪 Compares how tools behave in stateless vs. conversational contexts
- 🧠 Uses `gpt-4o` via `langchain_openai.ChatOpenAI` (can be swapped with other models)

---

## Project Structure

```
project/
├── test 3 tools without internet.ipynb  # Main notebook with all test logic
├── requirements.txt                     # Python dependencies
└── README.md                            # You are here
```

---

## Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/langchain-offline-tools.git
cd langchain-offline-tools
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Set your OpenAI API key**
```bash
export OPENAI_API_KEY=your_api_key_here
```

---

## Running the Notebook

Launch the notebook:
```bash
jupyter notebook test\ 3\ tools\ without\ internet.ipynb
```

Make sure your `.env` or environment contains a valid OpenAI key, even if you're running offline tools (to initialize the LLM interface).

---

## Example Tools Used

| Tool Name            | Functionality                                       |
|----------------------|-----------------------------------------------------|
| `YouTubeSearchTool`  | Searches YouTube videos based on a query            |
| `WikipediaQueryRun`  | Queries Wikipedia API for quick summaries           |
| `StackExchangeAPIWrapper` | Answers questions using StackExchange DB         |

---

## Dependencies

See `requirements.txt` for the full list, but key packages include:
- `langchain`
- `langchain_openai`
- `openai`
- `pandas`
- `tavily`
- `wikipedia-api-wrapper`

---

## License

MIT License.
