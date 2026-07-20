# Python Web Scraper

A robust Python web scraping project that collects book information from the **Books to Scrape** demo website and exports the data into a structured CSV file for further analysis.

This project demonstrates practical web scraping techniques using **Requests**, **BeautifulSoup**, **Pandas**, and object-oriented programming principles.

**You can also use any better static HTML page other than Books-To-Scrape that requires similar info processing techniques**

---

## 🚀 Features

- Scrapes book information from multiple pages
- Extracts:
  - Book Title
  - Price
  - Star Rating
  - Stock Availability
- Converts star ratings into numeric values
- Handles HTTP requests with automatic retries
- Uses logging for monitoring scraper progress
- Stores data in a clean CSV file
- Organized using Python classes and dataclasses

---

## 🛠️ Technologies Used

- Python 3
- Requests
- BeautifulSoup4
- Pandas
- Dataclasses
- urllib3 Retry
- Logging

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/your-repository-name.git
```

Move into the project directory:

```bash
cd your-repository-name
```

Install the required packages:

```bash
pip install requests beautifulsoup4 pandas
```

---

## Running the Project

Open the notebook:

```
WebScrappingPython.ipynb
```

Run each cell in order.

After execution, a CSV file named:

```
books_catalog.csv
```

will be generated containing all scraped book data.

---


## 🌐 Data Source

This project uses the public website (You can use any other static HTML page) :

**Books to Scrape**

http://books.toscrape.com/


---
