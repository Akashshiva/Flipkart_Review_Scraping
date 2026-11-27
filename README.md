# Flipkart Review Scraper

A Flask web application that searches Flipkart products and collects the reviews shown on the selected product page. Results are displayed in the browser and persisted to MongoDB for later analysis.

> **Note:** The scraper depends on Flipkart's page structure and access policies, which may change. Use it responsibly and in accordance with the website's terms of service.

## Features

- Search for a product from a simple web interface
- Extract reviewer name, rating, review heading, and review text
- Display the collected reviews in a results page
- Store review records in MongoDB
- Write application events to `scrapper.log`

## Technology Stack

Python · Flask · Beautiful Soup · Requests · PyMongo · HTML/CSS

## Project Structure

```text
.
├── app.py              # Flask routes and scraping workflow
├── requirements.txt    # Python dependencies
├── templates/          # HTML pages
└── static/             # Styling assets
```

## Getting Started

### Prerequisites

- Python 3.9 or later
- A MongoDB deployment

### Installation

```bash
git clone https://github.com/Akashshiva/Flipkart_Review_Scraping.git
cd Flipkart_Review_Scraping
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

Configure the application with a MongoDB connection string before running it. Keep credentials out of source control and supply them through an environment variable or local configuration file.

### Run Locally

```bash
python app.py
```

Open the local address shown by Flask, submit a product search term, and review the results.

## Data Fields

Each saved review record contains:

| Field | Description |
| --- | --- |
| `Product` | Search term used for the product |
| `Name` | Reviewer name when available |
| `Rating` | Rating displayed on the product page |
| `CommentHead` | Review headline |
| `Comment` | Review body |

## Limitations

- HTML selectors can break when Flipkart changes its website.
- Only reviews available in the fetched page are collected.
- This project is intended for educational and portfolio use.

## License

No license has been specified. Add a license before using or distributing this project beyond personal or educational purposes.
