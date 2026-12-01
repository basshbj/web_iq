# Web IQ Exploration

A Python notebook exploring Microsoft Web IQ APIs for retrieving public-web information with source URLs and citations.

## What's included

- [Exploration notebook](web_iq_exploration.ipynb): examples of Auto, web, news, image, video, and places search, plus page retrieval with Browse.
- [Python dependencies](requirements.txt): `webiq` and `python-dotenv`.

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
