# PDAP-Scrapers Command Reference

**Version:** 1.0
**Last Updated:** 2025-11-16
**Project:** Police Data Accessibility Project - Web Scrapers

---

## Table of Contents

1. [Running Scrapers](#running-scrapers)
2. [List PDF Scrapers](#list-pdf-scrapers)
3. [OpenData Scrapers](#opendata-scrapers)
4. [CrimeGraphics Scrapers](#crimegraphics-scrapers)
5. [Custom Scrapers](#custom-scrapers)
6. [Setup GUI](#setup-gui)
7. [ETL Commands](#etl-commands)
8. [Testing](#testing)
9. [Data Models](#data-models)
10. [Utilities](#utilities)

---

## Running Scrapers

### Basic Execution

Run any scraper by executing its Python file:

```bash
python3 /path/to/scraper.py
```

**Example - Berkeley Daily Data:**

```bash
cd USA/CA/alameda_county/municipality/berkely/
python3 berkely_opendata_daily.py
```

### With PII Collection

By default, PII is automatically redacted. To preserve PII:

```bash
python3 scraper.py --collect_pii=true
```

**Example:**

```bash
python3 /USA/FL/Bay/Court/scraper/Scraper.py --collect_pii=true
```

### Running from Project Root

```bash
# From project root
python3 USA/CA/kern_county/municipal/delano/scraper.py
```

### Expected Output

```
 [*] Getting webpage and parsing
 [*] Extracting info.
 [?] important is False, using non_important
   [*] Opening url_name.txt
   [*] Adding only important lines to 2url_name.txt
 [*] Done writing
 [*] Downloading files
100%|████████████████████████| 45/45 [00:23<00:00,  1.92it/s]
 [*] Metadata saved to data/metadata.json
```

---

## List PDF Scrapers

**Purpose:** Extract PDF files from directory listing pages.

**Function:** `list_pdf_v3(configs, save_dir, **options)`

**Location:** `/common/base_scrapers/list_pdf_scrapers/list_pdf_v3.py`

### Basic Example

```python
import sys
from pathlib import Path

# Add project root to Python path
p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))

from common.base_scrapers.list_pdf_scrapers import list_pdf_v3

# Configuration
configs = {
    "webpage": "https://example.gov/police/reports",
    "web_path": "/police/reports/",
    "domain": "https://example.gov",
    "domain_included": False,
    "sleep_time": 2,
    "non_important": ["draft", "preliminary", "test"]
}

# Run scraper
list_pdf_v3(configs, "./data/")

# Import ETL at end
import etl
```

### Advanced Example with Table Extraction

```python
from common.base_scrapers.list_pdf_scrapers import list_pdf_v3

configs = {
    "webpage": "https://police.cityofexample.gov/documents/",
    "web_path": "/documents/",
    "domain": "https://police.cityofexample.gov",
    "domain_included": False,
    "sleep_time": 2,
    "non_important": ["draft", "temp", "old"],
    "csv_dir": "./data/csv/",
    "debug": False
}

list_pdf_v3(
    configs,
    save_dir="./data/pdfs/",
    important=False,         # Use non_important filter (exclude)
    extract_tables=True,     # Extract tables from PDFs
    flavor="stream",         # Camelot extraction mode
    no_overwrite=True,       # Don't overwrite existing files
    add_date=True,           # Add date to filename
    name_in_url=True,        # Filename is in URL
    delete=True,             # Delete temporary files
    debug=False             # Disable debug output
)

import etl
```

### Using "Important" Filter (Include Mode)

Instead of excluding files, include only files matching keywords:

```python
configs = {
    "webpage": "https://police.example.gov/reports/",
    "web_path": "/reports/",
    "domain": "https://police.example.gov",
    "domain_included": False,
    "sleep_time": 2,
    "important": ["final", "approved", "2024", "annual"]  # Include these
}

list_pdf_v3(
    configs,
    save_dir="./data/",
    important=True  # Switch to include mode
)
```

### Parameters Reference

#### configs Dictionary

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `webpage` | str | Yes | - | Full URL of the listing page |
| `web_path` | str | Yes | - | Path component to match in links |
| `domain` | str | Yes | - | Base domain for relative URLs |
| `domain_included` | bool | No | False | Whether links already include domain |
| `sleep_time` | int | Yes | - | Seconds to wait between requests |
| `non_important` | list[str] | No | [] | Keywords to exclude (if important=False) |
| `important` | list[str] | No | [] | Keywords to include (if important=True) |
| `csv_dir` | str | No | None | Directory for extracted CSV tables |
| `debug` | bool | No | False | Enable debug output |

#### Function Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `configs` | dict | Required | Configuration dictionary |
| `save_dir` | str | Required | Directory to save downloaded files |
| `debug` | bool | False | Enable verbose output |
| `delete` | bool | True | Delete temporary files after completion |
| `important` | bool | False | Use include mode instead of exclude mode |
| `try_overwite` | bool | False | Deprecated, use no_overwrite |
| `name_in_url` | bool | True | Whether filename is in the URL |
| `add_date` | bool | False | Add timestamp to filenames |
| `extract_name` | bool | False | Extract name from link text instead of URL |
| `no_overwrite` | bool | False | Prevent overwriting existing files |
| `flavor` | str | "stream" | Camelot PDF extraction mode: "stream" or "lattice" |
| `extract_tables` | bool | False | Extract tables from PDFs using Camelot |
| `configs_file` | bool | False | Backward compatibility flag, leave False |

### Real-World Example: Delano Police Department

**Location:** `/USA/CA/kern_county/municipal/delano/scraper.py`

```python
import sys
from pathlib import Path

p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))

from common.base_scrapers.list_pdf_scrapers import list_pdf_v3

configs = {
    "webpage": "https://www.cityofdelano.org/departments/police-department/crime-statistics",
    "web_path": "/departments/police-department/",
    "domain": "https://www.cityofdelano.org",
    "domain_included": False,
    "sleep_time": 2,
    "non_important": ["draft"]
}

list_pdf_v3(configs, "./data/")

import etl
```

### Camelot Flavors

**Stream Mode** (default):
- Best for: Borderless tables
- Uses: Text position detection
- Speed: Faster

```python
list_pdf_v3(configs, "./data/", extract_tables=True, flavor="stream")
```

**Lattice Mode:**
- Best for: Tables with visible borders
- Uses: Line detection
- Accuracy: Higher for bordered tables

```python
list_pdf_v3(configs, "./data/", extract_tables=True, flavor="lattice")
```

---

## OpenData Scrapers

**Purpose:** Download data from API endpoints (JSON, CSV, XLSX).

**Function:** `opendata_scraper(save_url, save_folder, save_subfolder=False)`

**Location:** `/common/base_scrapers/opendata/opendata_scraper_2.py`

### Basic Example

```python
import sys
from pathlib import Path

p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))

from common.base_scrapers.opendata import opendata_scraper

# List of [subfolder, url] pairs
save_url = [
    ["incidents/", "https://data.example.gov/resource/abc-123.csv"],
    ["arrests/", "https://data.example.gov/resource/xyz-456.json"],
]

save_folder = "./data/"

opendata_scraper(save_url, save_folder, save_subfolder=True)

import etl
```

### Single Endpoint

```python
from common.base_scrapers.opendata import opendata_scraper

save_url = [
    ["", "https://data.cityofberkeley.info/resource/ysvs-bcge.csv"]
]

opendata_scraper(save_url, "./data/", save_subfolder=False)
```

### Multiple Endpoints with Subfolders

```python
from common.base_scrapers.opendata import opendata_scraper

save_url = [
    ["daily/", "https://data.cityofberkeley.info/resource/ysvs-bcge.csv"],
    ["cfs/", "https://data.cityofberkeley.info/Public-Safety/k2nh-s5h5"],
    ["stop_data/", "https://data.cityofberkeley.info/resource/4tbf-3yt8.json"],
    ["stop_data/weekly/", "https://data.cityofberkeley.info/resource/weekly.csv"],
]

opendata_scraper(save_url, "./data/", save_subfolder=True)
```

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `save_url` | list | Yes | - | List of [subfolder, url] pairs |
| `save_folder` | str | Yes | - | Base directory for saved files |
| `save_subfolder` | bool | No | False | Create subdirectories for each URL |

### URL Format

Each item in `save_url` is a list with two elements:

```python
["subfolder_path/", "https://api.endpoint.com/data"]
```

- **First element:** Subdirectory name (empty string for no subdirectory)
- **Second element:** Full URL to the data endpoint

### Supported Formats

The scraper automatically detects content type:

- **CSV** (.csv)
- **JSON** (.json)
- **Excel** (.xlsx, .xls)
- **Plain text** (.txt)

### Real-World Example: Berkeley Police Department

**Location:** `/USA/CA/alameda_county/municipality/berkely/berkely_opendata.py`

```python
import sys
from pathlib import Path

p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))

from common.base_scrapers.opendata import opendata_scraper

save_url = [
    ["stop_data/", "https://data.cityofberkeley.info/resource/ysvs-bcge.csv"],
    ["stop_data/action_taken/", "https://data.cityofberkeley.info/resource/6e9j-pj9p.json"],
    ["stop_data/basis/", "https://data.cityofberkeley.info/resource/6e9j-pj9p.json"],
]

save_folder = "./data/"

opendata_scraper(save_url, save_folder, save_subfolder=True)

import etl
```

### Expected Output Structure

```
data/
├── stop_data/
│   ├── ysvs-bcge_2024-11-16.csv
│   ├── action_taken/
│   │   └── 6e9j-pj9p_2024-11-16.json
│   └── basis/
│       └── 6e9j-pj9p_2024-11-16.json
└── metadata.json
```

### Change Detection

The scraper uses MD5 hashing to detect changes:

```python
# First run: Downloads file
opendata_scraper(save_url, "./data/")

# Second run: No changes, skips download
opendata_scraper(save_url, "./data/")
# Output: "No changes detected"
```

---

## CrimeGraphics Scrapers

**Purpose:** Scrape data from CrimeGraphics police data platforms.

**Location:** `/common/base_scrapers/crimegraphics/`

### Bulletin Scraper

**Function:** `crimegraphics_bulletin(configs)`

**Purpose:** Scrape daily crime bulletins

```python
import sys
from pathlib import Path

p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))

from common.base_scrapers.crimegraphics import crimegraphics_bulletin

configs = {
    "url": "https://crimegraphics.com/CrimeMap/",
    "MYAGCODE": "DEPT123",  # Department code
    "save_dir": "./data/bulletins/",
    "stats": True,  # Enable performance statistics
}

crimegraphics_bulletin(configs)

import etl
```

### Arrest Scraper

**Function:** `crimegraphics_arrest(configs)`

**Purpose:** Scrape arrest records

```python
from common.base_scrapers.crimegraphics import crimegraphics_arrest

configs = {
    "url": "https://crimegraphics.com/CrimeMap/",
    "MYAGCODE": "DEPT123",
    "save_dir": "./data/arrests/",
    "stats": True,
}

crimegraphics_arrest(configs)
```

### CLERY Scraper

**Function:** `crimegraphics_clery(configs)`

**Purpose:** Scrape CLERY Act college crime data

```python
from common.base_scrapers.crimegraphics import crimegraphics_clery

configs = {
    "url": "https://crimegraphics.com/CrimeMap/",
    "MYAGCODE": "COLLEGE123",
    "save_dir": "./data/clery/",
    "stats": True,
}

crimegraphics_clery(configs)
```

### Configuration Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | str | Yes | CrimeGraphics base URL |
| `MYAGCODE` | str | Yes | Agency code for the department |
| `save_dir` | str | Yes | Directory to save data |
| `stats` | bool | No | Enable performance statistics |

### Finding Your Agency Code

Agency codes are typically found in the CrimeGraphics URL:

```
https://crimegraphics.com/CrimeMap/?agency=DEPT123
                                             ^^^^^^^^
                                             This is MYAGCODE
```

### Output Format

CrimeGraphics scrapers save data as JSON:

```json
{
    "bulletins": [
        {
            "case_number": "2024-00123",
            "date": "2024-11-16",
            "type": "Burglary",
            "location": "123 Main St",
            "description": "Residential burglary"
        }
    ],
    "timestamp": "2024-11-16 10:30:00",
    "hash": "abc123def456"
}
```

### Performance Statistics

When `stats=True`:

```
CrimeGraphics Bulletin Scraper
==============================
Request time:  1.23s
Parse time:    0.45s
Search time:   0.12s
Total time:    1.80s
Records found: 45
```

---

## Custom Scrapers

### Selenium Scraper Example

**Purpose:** Scrape JavaScript-rendered sites and handle CAPTCHAs

**Example:** Florida Bay County Court Scraper

**Location:** `/USA/FL/Bay/Court/scraper/Scraper.py`

```python
import sys
from pathlib import Path
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import json
import os

# Setup
p = Path(__file__).resolve().parents[6]
sys.path.insert(1, str(p))

# Configure WebDriver
def setup_driver():
    options = webdriver.ChromeOptions()
    options.add_argument('--headless')
    options.add_argument('--no-sandbox')
    options.add_argument('--disable-dev-shm-usage')
    driver = webdriver.Chrome(options=options)
    return driver

# Main scraper
def scrape_court_records(start_year, end_year):
    driver = setup_driver()
    session_file = "session_state.json"

    # Load previous state if exists
    if os.path.exists(session_file):
        with open(session_file, 'r') as f:
            state = json.load(f)
            start_year = state.get('year', start_year)
            start_case = state.get('case', 1)
    else:
        start_case = 1

    try:
        for year in range(start_year, end_year + 1):
            for case_num in range(start_case, 10000):
                # Navigate to search page
                driver.get("https://example.court.gov/search")

                # Fill search form
                year_input = driver.find_element(By.ID, "year")
                year_input.send_keys(str(year))

                case_input = driver.find_element(By.ID, "case_number")
                case_input.send_keys(str(case_num))

                # Submit form
                submit_btn = driver.find_element(By.ID, "submit")
                submit_btn.click()

                # Wait for results
                WebDriverWait(driver, 10).until(
                    EC.presence_of_element_located((By.CLASS_NAME, "results"))
                )

                # Extract data
                results = driver.find_elements(By.CLASS_NAME, "case-info")
                for result in results:
                    # Process each result
                    case_data = {
                        'year': year,
                        'case': case_num,
                        'data': result.text
                    }
                    save_case_data(case_data)

                # Save progress
                save_session_state(year, case_num)

            # Reset case counter for new year
            start_case = 1

    finally:
        driver.quit()

def save_session_state(year, case):
    with open("session_state.json", 'w') as f:
        json.dump({'year': year, 'case': case}, f)

def save_case_data(data):
    # Save to CSV or JSON
    pass

if __name__ == "__main__":
    scrape_court_records(2020, 2024)
```

### BeautifulSoup HTML Scraper

```python
import requests
from bs4 import BeautifulSoup
import csv
import sys
from pathlib import Path

p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))

def scrape_table(url, save_path):
    # Fetch page
    response = requests.get(url)
    soup = BeautifulSoup(response.text, 'html.parser')

    # Find table
    table = soup.find('table', {'class': 'data-table'})

    # Extract headers
    headers = [th.text.strip() for th in table.find_all('th')]

    # Extract rows
    rows = []
    for tr in table.find_all('tr')[1:]:  # Skip header row
        cells = [td.text.strip() for td in tr.find_all('td')]
        rows.append(cells)

    # Save to CSV
    with open(save_path, 'w', newline='') as f:
        writer = csv.writer(f)
        writer.writerow(headers)
        writer.writerows(rows)

    print(f"Saved {len(rows)} rows to {save_path}")

if __name__ == "__main__":
    scrape_table(
        "https://police.example.gov/statistics",
        "./data/statistics.csv"
    )
```

---

## Setup GUI

**Purpose:** Interactive GUI for creating new scraper folders

**Location:** `/setup_gui/ScraperSetup.py`

### Running the GUI

**Mac/Linux:**

```bash
cd setup_gui/
python3 ScraperSetup.py
```

**Windows:**

Double-click the executable or run:

```cmd
python ScraperSetup.py
```

### GUI Workflow

1. **Enter agency information:**
   - State
   - County
   - Jurisdiction type (municipality, college, etc.)
   - Jurisdiction name

2. **Agency lookup:**
   - Searches DoltHub for matching agency
   - Auto-fills coordinates, FIPS codes

3. **Dataset configuration:**
   - Enter dataset URL
   - Select data type (incidents, arrests, etc.)
   - Choose format (PDF, CSV, JSON, API)
   - Set update frequency

4. **Generate files:**
   - Creates folder structure
   - Generates `schema.json`
   - Creates template `scraper.py`
   - Creates blank `etl.py`
   - Creates `README.md` template

### Generated Structure

```
USA/STATE/COUNTY/TYPE/JURISDICTION/
├── scraper.py
├── etl.py
├── schema.json
├── README.md
└── data/
```

### Video Tutorial

Watch [@Pythonidaer's walkthrough](https://www.youtube.com/watch?v=oJxXkSytreE) for detailed GUI usage.

---

## ETL Commands

**Location:** `/common/etl/main.py`

### Loading Data into Dolt

```python
from common.etl.main import schema_load

# Load data from schema
schema = schema_load(
    schema_path="./schema.json",
    branch='master'
)
```

### Workflow

1. Initializes Dolt repository
2. Creates new branch for changes
3. Reads `schema.json`
4. Gets agency from database
5. Processes each dataset
6. Loads CSV files
7. **Manual review required**
8. **Manual commit required**

### PDF Table Extraction

```python
from common.etl import pdf_extract

# Extract tables from PDFs to CSV
pdf_extract(
    pdf_directory="./data/pdfs/",
    csv_directory="./data/csv/",
    flavor="stream"  # or "lattice"
)
```

### Camelot Extraction

```python
import camelot

# Read tables from PDF
tables = camelot.read_pdf(
    'document.pdf',
    flavor='stream',  # or 'lattice'
    pages='all'       # or '1,2,3' or '1-5'
)

# Save each table
for i, table in enumerate(tables):
    table.to_csv(f'table_{i}.csv')

# Check extraction accuracy
print(f"Accuracy: {table.accuracy}%")
print(f"Whitespace: {table.whitespace}%")
```

---

## Testing

### Running Tests

**All tests:**

```bash
pytest
```

**Specific test file:**

```bash
pytest common/pii/tests/test_Pii.py
```

**With verbose output:**

```bash
pytest -v
```

**With output capture disabled:**

```bash
pytest -s
```

### Writing Tests

**Location:** Create tests in `tests/` subdirectory

**Example test file:**

```python
import pytest
from common.base_scrapers.list_pdf_scrapers import list_pdf_v3

def test_list_pdf_basic(tmp_path):
    """Test basic list_pdf_v3 functionality."""
    configs = {
        "webpage": "https://example.gov/docs",
        "web_path": "/docs/",
        "domain": "https://example.gov",
        "domain_included": False,
        "sleep_time": 1,
        "non_important": ["draft"]
    }

    save_dir = tmp_path / "data"

    # Should not raise
    list_pdf_v3(configs, str(save_dir))

    # Check output directory created
    assert save_dir.exists()

def test_pii_redaction():
    """Test PII redaction system."""
    from common.pii import Pii
    from absl import flags

    # Default: redacted
    flags.FLAGS.collect_pii = False
    name = Pii.String("John Doe")
    assert str(name) == "[redacted]"

    # With flag: preserved
    flags.FLAGS.collect_pii = True
    name = Pii.String("John Doe")
    assert str(name) == "John Doe"

    # Reset
    flags.FLAGS.collect_pii = False
```

### Test Fixtures

**PII Flag Fixture** (in `/conftest.py`):

```python
import pytest
from absl import flags

@pytest.fixture(scope="session", autouse=True)
def absl_flags():
    flags.FLAGS(sys.argv)
    return flags.FLAGS
```

---

## Data Models

### Creating Records

```python
from common.record import Record, Charge
from common.pii import Pii

# Create a charge
charge = Charge(
    count=1,
    statute="5-64-443",
    description="DUI - First Offense",
    level="Misdemeanor",
    degree="A",
    disposition="Guilty",
    disposition_date="2024-01-15",
    offense_date="2023-12-01"
)

# Create a record
record = Record(
    id="AR-2024-00123",
    state="AR",
    county="Pulaski",
    case_num="CR-2024-00123",
    first_name=Pii.String("John"),
    last_name=Pii.String("Doe"),
    dob=Pii.String("1985-03-15"),
    race="W",
    sex="M",
    arrest_date="2023-12-01",
    filing_date="2023-12-05",
    arresting_officer=Pii.String("Officer Smith"),
    arresting_officer_badge_number=Pii.String("1234"),
    charges=[charge]
)

print(record.first_name)  # "[redacted]" (default)
```

### Using Builder Pattern

```python
from common.record import RecordBuilder, ChargeBuilder
from common.pii import Pii

record = (
    RecordBuilder()
    .id("AR-2024-00123")
    .state("AR")
    .county("Pulaski")
    .case_num("CR-2024-00123")
    .first_name(Pii.String("John"))
    .last_name(Pii.String("Doe"))
    .dob(Pii.String("1985-03-15"))
    .race("W")
    .sex("M")
    .arrest_date("2023-12-01")
    .add_charge(
        ChargeBuilder()
        .count(1)
        .statute("5-64-443")
        .description("DUI")
        .level("Misdemeanor")
        .build()
    )
    .build()
)
```

### PII Protection

```python
from common.pii import Pii
from absl import flags

# Default: PII redacted
name = Pii.String("John Doe")
print(name)  # "[redacted]"

# Enable PII collection
flags.FLAGS.collect_pii = True
name = Pii.String("John Doe")
print(name)  # "John Doe"

# String sequences
attorneys = Pii.StringSequence(["Smith", "Jones", "Davis"])
print(attorneys)  # ("[redacted]", "[redacted]", "[redacted]")
```

---

## Utilities

### Change Detection

```python
from common.utils.website_hasher import page_update

url = "https://example.gov/data"
hash_file = "data/hash.txt"

if page_update(url, hash_file):
    print("Page has changed, scraping...")
    scrape_data(url)
else:
    print("No changes detected")
```

### File Downloading

```python
from common.utils.file_downloaders import download_file

download_file(
    url="https://example.gov/report.pdf",
    save_path="./data/report.pdf",
    headers={"User-Agent": "PDAP-Scraper/1.0"}
)
```

### Metadata Generation

```python
from common.utils.metadata import create_metadata
import datetime

run_start = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%S %Z")

# ... scraping code ...

create_metadata(
    webpage_url="https://example.gov/data",
    run_start=run_start
)

# Creates data/metadata.json:
# {
#     "source_url": "https://example.gov/data",
#     "run_start": "2024-11-16 10:30:00 UTC",
#     "run_end": "2024-11-16 10:32:15 UTC",
#     "duration_seconds": 135,
#     "scraper_version": "1.0"
# }
```

### Extract Info (List PDF)

```python
from common.utils.list_pdf_utils import extract_info
from bs4 import BeautifulSoup
import requests

html = requests.get("https://example.gov/docs").text
soup = BeautifulSoup(html, "html.parser")

configs = {
    "web_path": "/docs/",
    "domain": "https://example.gov",
    "domain_included": False
}

# Extracts links to url_name.txt
extract_info(soup, configs, extract_name=False, name_in_url=True)
```

### Get Files (List PDF)

```python
from common.utils.list_pdf_utils import get_files

# Downloads files listed in url_name.txt
get_files(
    save_dir="./data/",
    sleep_time=2,
    debug=False,
    delete=True,
    no_overwrite=True,
    add_date=True,
    name_in_url=True
)
```

---

## Command-Line Flags

### PII Collection Flag

```bash
python3 scraper.py --collect_pii=true
python3 scraper.py --collect_pii=false  # default
```

### Debug Mode

Most scrapers support debug mode via config:

```python
configs = {
    "debug": True,
    # ... other configs
}
```

---

## Environment Variables

### Python Path

Scrapers automatically add project root to Python path:

```python
from pathlib import Path
import sys

p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))
```

### Dolt Configuration

For ETL operations:

```bash
export DOLT_ROOT_PATH=/path/to/dolt/repos
```

---

## Common Patterns

### Standard Scraper Template

```python
#!/usr/bin/env python3
import sys
from pathlib import Path

# Add project root to path
p = Path(__file__).resolve().parents[5]  # Adjust depth as needed
sys.path.insert(1, str(p))

# Import base scraper
from common.base_scrapers.list_pdf_scrapers import list_pdf_v3

# Configure
configs = {
    "webpage": "https://example.gov/docs",
    "web_path": "/docs/",
    "domain": "https://example.gov",
    "domain_included": False,
    "sleep_time": 2,
    "non_important": ["draft"]
}

# Run
list_pdf_v3(configs, "./data/")

# Import ETL
import etl
```

### Progress Tracking

```python
from tqdm import tqdm
import time

items = range(100)

for item in tqdm(items, desc="Processing"):
    # Do work
    time.sleep(0.1)

# Output:
# Processing: 100%|████████████████████| 100/100 [00:10<00:00,  9.99it/s]
```

### Rate Limiting

```python
import time

sleep_time = 2  # seconds

for url in urls:
    download(url)
    time.sleep(sleep_time)  # Respect robots.txt
```

---

## Troubleshooting

### Import Errors

**Error:**
```
ModuleNotFoundError: No module named 'common'
```

**Solution:**
Check path resolution depth:

```python
# Try different depths
p = Path(__file__).resolve().parents[3]  # From state level
p = Path(__file__).resolve().parents[4]  # From county level
p = Path(__file__).resolve().parents[5]  # From jurisdiction level
```

### ABSL Flags Error

**Error:**
```
RuntimeError: FLAGS already defined
```

**Solution:**
Ensure `conftest.py` has ABSL fixture for pytest.

### Selenium Errors

**Error:**
```
selenium.common.exceptions.WebDriverException: 'chromedriver' executable needs to be in PATH
```

**Solution:**
Install ChromeDriver:

```bash
# Mac
brew install chromedriver

# Linux
sudo apt-get install chromium-chromedriver

# Or download from https://chromedriver.chromium.org/
```

### PDF Extraction Errors

**Error:**
```
No tables found in PDF
```

**Solutions:**
1. Try different flavor: `flavor="lattice"` instead of `"stream"`
2. Specify pages: `pages='1,2,3'`
3. Check if PDF is scanned (needs OCR)

---

## Best Practices

1. **Always respect robots.txt** - Use `sleep_time` configuration
2. **Use base scrapers** - Don't reinvent the wheel
3. **Handle errors gracefully** - Use try/except blocks
4. **Document your scraper** - Fill out README.md
5. **Test locally first** - Before submitting PR
6. **Follow PEP8** - Use Black formatter
7. **Protect PII** - Use Pii wrappers for sensitive data
8. **Version control data** - Use git for code, Dolt for data
9. **Track metadata** - Use `create_metadata()` function
10. **Import ETL at end** - Always `import etl` as last line

---

## Quick Reference Card

### Most Common Commands

```bash
# Run scraper
python3 scraper.py

# Run with PII
python3 scraper.py --collect_pii=true

# Run tests
pytest

# Setup new scraper
cd setup_gui && python3 ScraperSetup.py

# Format code
black scraper.py

# Lint code
flake8 scraper.py --max-line-length=127
```

### Most Common Imports

```python
# Base scrapers
from common.base_scrapers.list_pdf_scrapers import list_pdf_v3
from common.base_scrapers.opendata import opendata_scraper
from common.base_scrapers.crimegraphics import crimegraphics_bulletin

# Data models
from common.record import Record, Charge, RecordBuilder, ChargeBuilder
from common.pii import Pii

# Utilities
from common.utils.metadata import create_metadata
from common.utils.website_hasher import page_update
```

---

## Additional Resources

- **Main Docs:** https://docs.pdap.io/
- **Discord:** https://discord.gg/wMqex8nKZJ
- **DoltHub:** https://www.dolthub.com/repositories/pdap/datasets
- **GitHub Issues:** https://github.com/Police-Data-Accessibility-Project/PDAP-Scrapers/issues

---

**Navigation:**
- [← Back to Documentation Index](/docs/index.md)
- [Technical Analysis →](/claude.md)
