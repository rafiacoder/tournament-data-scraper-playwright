Tournament Scraper – Automated Basketball Event Data Extractor
About the Project

This project is a web automation and data extraction tool built with Python and Playwright.
It automatically scrapes basketball tournament details (name, date, location, contacts, director) from Exposure Events website and saves them to CSV — no manual effort required!

This project demonstrates my skills in:

Web scraping using Playwright (async API)

Browser automation with stealth configuration

Dynamic filtering and pagination handling

Data processing and CSV export

Building modular, production-ready Python scripts

Tech Stack & Tools

Programming Language: Python 3.11+

Libraries: Playwright (async), asyncio, csv

Other Tools: Virtual environment, Git/GitHub

Browser Automation: Chromium with stealth mode (randomized user agents)

Features

Fully automated — opens browser, applies filters, and scrapes data

Supports date filtering (01/01/2025 – 12/31/2025 in current version)

Writes data in real-time to CSV (avoids losing progress)

Handles pagination dynamically — no manual clicking required

Clean and modular code structure for easy modification

How It Works

Browser setup – Launches Chromium with stealth headers and random user-agent.

Filter automation – Applies custom filters for event type and date range.

Data extraction – Visits each event page and scrapes tournament info.

Storage – Saves all results into output/tournaments.csv.

Project Structure
tournament-scraper/
│
├── scraping.py           # Core scraper logic
├── filter_automation.py  # Automates search filters
├── browser_config.py     # Configures stealth browser context
├── main.py               # Entry point for running the scraper
├── output/
│   └── tournaments.csv   # Scraped data saved here
└── requirements.txt      # Python dependencies

Installation & Run
# 1. Clone repo
git clone https://github.com/your-username/tournament-scraper.git
cd tournament-scraper

# 2. Create and activate virtual environment
python -m venv myenv
myenv\Scripts\activate    # Windows

# 3. Install dependencies
pip install playwright
playwright install

# 4. Run scraper
python main.py

Sample Output (CSV)
Tournament Name, Date, Location, Phone, Email, Director
Example Tournament, Jan 10–12 2025, Dallas, TX, 123-456-7890, info@example.com, John Doe
...

Why This Project?

I built this project to demonstrate end-to-end automation skills —
from browser control and data scraping to clean code organization and GitHub deployment.
It’s a solid example of Python automation in real-world scenarios.

Skills Demonstrated

Python (async programming)

Web scraping with Playwright

Data engineering (CSV pipeline)

Browser stealth and anti-bot evasion

Version control (Git/GitHub)

Writing production-grade modular code

Future Enhancements

CLI options for custom date range / event type

Error handling and logging improvements

Deployable cloud scraper with scheduled runs
