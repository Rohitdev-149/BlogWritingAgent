# Blog Writing Agent

A Streamlit application that uses LangGraph and OpenAI to plan, research, write, and format blog posts. It can optionally add technical diagrams or images through Google's Gemini image API.

## Features

- Topic-to-blog workflow with planning and section-based writing
- Optional live research through Tavily
- Markdown preview and saved Markdown files
- Optional Gemini-generated images placed inside the blog
- Downloadable Markdown and image bundles
- Past-blog browsing from the Streamlit sidebar

## Requirements

- Python 3.10 or newer
- OpenAI API key
- Tavily API key (optional, for web research)
- Google API key (optional, for generated images)

## Setup

From the project directory:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```dotenv
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_API_KEY=your_google_api_key
```

`TAVILY_API_KEY` is optional. Without it, the app continues in closed-book or hybrid mode without live Tavily results. `GOOGLE_API_KEY` is optional; if image generation is requested but the key is unavailable, the Markdown remains usable and includes a generation-failure fallback.

## Run

```powershell
streamlit run bwa_frontend.py
```

Open the local URL shown by Streamlit. Enter a topic in the sidebar and select **Generate Blog**.

## Output

Generated blogs are saved as Markdown files in the project root. Their names are based on the generated blog title. Images are saved in the `images/` directory and are linked from the Markdown.

The Streamlit interface provides:

- Plan and evidence tabs
- Markdown preview
- Generated image previews
- A Markdown bundle download
- A separate images ZIP download
- Past-blog selection
