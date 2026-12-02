# Web IQ Exploration

Microsoft Web IQ retrieves public-web information for your AI application. It supplies evidence and citations; your chosen LLM uses them to produce the final answer.

There are three useful distinctions: what you retrieve, how automatically it searches, and the format returned.

## Search and retrieval types

| Type | What it returns | When to use it |
|---|---|---|
| Web Search | Ranked web pages with query-relevant content and source URLs. | General research, documentation, competitor information, or fact-finding. |
| News Search | News articles with source information and relevant content. | Recent announcements, current events, and industry monitoring. |
| Image Search | Image results, URLs, thumbnails, and metadata—not the hosting page’s full text. | Finding visual references or images relevant to a topic. |
| Video Search | Video results with titles, URLs, thumbnails, and metadata. | Finding demonstrations, tutorials, or recordings. |
| Places | Structured place information, such as addresses, opening hours, reviews, and photos. | Local-business discovery and location-based applications. |
| Browse | Extracted content from a specific URL you provide. | Reading a known page or examining a search result more closely. |
| Auto | Automatically selected evidence types with citations, potentially combining web, news, images, videos, weather, and time-zone information. | Letting Web IQ choose the appropriate evidence types for a question. |
| Commerce — private preview | Product search results, seller offers, prices, and product details. | Shopping discovery and comparison—not checkout or payments. |

Web Search vs. Browse: Search means “find relevant pages”; Browse means “read this particular page.” Browse normally uses indexed content. Its optional live-crawl fallback can fetch a missing page, but does not guarantee a fresh fetch on every request.

## Content formats—not separate search types

For Web Search, News, and supported Browse requests:

• passage returns query-relevant excerpts. Recommended for grounding because it reduces irrelevant content and token usage.
• text, markdown, or html return full-document representations and require full document access.

Practical choice: Start with Web Search + passages for controlled retrieval, Auto for automatic evidence selection, and Browse when you already know the URL.

## What's included

| Notebook | Covers |
|---|---|
| [00_websearch.ipynb](00_websearch.ipynb) | Web Search for ranked pages and query-relevant content. |
| [10_get_content_from_url.ipynb](10_get_content_from_url.ipynb) | Browse for retrieving content from a specific URL. |
| [20_media_search.ipynb](20_media_search.ipynb) | Image and video search. |
| [30_places_news.ipynb](30_places_news.ipynb) | News and places search. |
| [40_retrieve_evidences.ipynb](40_retrieve_evidences.ipynb) | Auto for automatically selected evidence types. |

## Prerequisites

- Python 3.
- VS Code with the Python and Jupyter extensions, or another Jupyter-compatible editor.
- A Web IQ API key. See the [Web IQ overview](https://learn.microsoft.com/en-us/web-iq/overview) for service setup.

## Getting started

From the repository root, run these commands in PowerShell:

```powershell
cd .\00_exploration
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt ipykernel
```

Create a `.env` file in this directory containing:

```dotenv
API_KEY=your_web_iq_api_key
```

Keep your API key private. `.env` files are ignored by Git.

Open the [notebook](web_iq_exploration.ipynb), select the Python interpreter from the virtual environment you just created as its kernel, and explore the examples. The cells make live API requests.

## License

[MIT](../LICENSE).
