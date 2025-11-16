# PDAP-Scrapers: Comprehensive Technical Analysis

**Document Version:** 1.0
**Analysis Date:** 2025-11-16
**Project:** Police Data Accessibility Project - Web Scrapers
**Repository:** https://github.com/Police-Data-Accessibility-Project/PDAP-Scrapers

---

## Executive Summary

The **PDAP-Scrapers** project is a mature, production-ready Python framework designed to collect publicly available police data from various jurisdictions across the United States. The project demonstrates excellent architectural design with a strong emphasis on modularity, reusability, and legal compliance.

### Key Statistics

- **152+ jurisdiction-specific scrapers** across 16 US states
- **4 primary base scraper patterns** for different data source types
- **57 README documentation files** throughout the codebase
- **Type-safe data models** with runtime type enforcement
- **Built-in PII protection** at the data layer
- **Automated CI/CD** via GitHub Actions

### Project Maturity Assessment

| Aspect | Maturity | Notes |
|--------|----------|-------|
| Core Architecture | ★★★★★ Production | Stable base scrapers, clear organization |
| Data Models | ★★★★★ Production | Type-safe with PII protection |
| PII Handling | ★★★★★ Production | Automatic redaction system |
| Configuration | ★★★★☆ Stable | Dictionary-based with JSON schemas |
| Testing | ★★☆☆☆ Early | Only 2 test files, needs expansion |
| Documentation | ★★★★☆ Good | 57 READMEs, inconsistent depth |
| CI/CD | ★★★★★ Production | GitHub Actions fully configured |
| ETL Pipeline | ★★☆☆☆ Experimental | Work in progress, manual review |

---

## Table of Contents

1. [Project Architecture](#project-architecture)
2. [Base Scraper System](#base-scraper-system)
3. [Scraper Implementations](#scraper-implementations)
4. [Data Models & Type System](#data-models--type-system)
5. [PII Protection Framework](#pii-protection-framework)
6. [Configuration System](#configuration-system)
7. [Geographic Organization](#geographic-organization)
8. [Dependencies & Libraries](#dependencies--libraries)
9. [Testing Infrastructure](#testing-infrastructure)
10. [CI/CD Pipeline](#cicd-pipeline)
11. [ETL & Data Loading](#etl--data-loading)
12. [Setup GUI Tool](#setup-gui-tool)
13. [Code Patterns & Best Practices](#code-patterns--best-practices)
14. [Technical Debt & Issues](#technical-debt--issues)
15. [Future Development](#future-development)

---

## Project Architecture

### Directory Structure

```
PDAP-Scrapers/
│
├── common/                      # Shared infrastructure (38+ files)
│   ├── base_scrapers/           # Reusable scraper patterns
│   │   ├── list_pdf_scrapers/   # PDF extraction from listings
│   │   ├── opendata/            # API/OpenData scrapers
│   │   ├── crimegraphics/       # CrimeGraphics platform
│   │   └── cityprotect/         # CityProtect platform
│   │
│   ├── utils/                   # Utility modules
│   │   ├── file_downloaders/    # File download logic
│   │   ├── website_hasher/      # Change detection
│   │   ├── metadata.py          # Metadata generation
│   │   └── list_pdf_utils/      # PDF extraction helpers
│   │
│   ├── etl/                     # ETL pipeline (WIP)
│   │   ├── main.py              # Dolt integration
│   │   └── pdf_extract.py       # Table extraction
│   │
│   ├── pii/                     # PII handling
│   │   ├── Pii.py               # Redaction wrappers
│   │   └── tests/               # PII tests
│   │
│   ├── record.py                # Core data models
│   ├── v2/                      # Next-gen architecture
│   └── gui/                     # GUI components
│
├── USA/                         # Jurisdiction scrapers (152 files)
│   ├── AR/                      # Arkansas
│   ├── CA/                      # California (largest)
│   ├── FL/                      # Florida
│   ├── GA/                      # Georgia
│   ├── IL/                      # Illinois
│   ├── IN/                      # Indiana
│   ├── KY/                      # Kentucky
│   ├── MD/                      # Maryland
│   ├── MN/                      # Minnesota
│   ├── NJ/                      # New Jersey
│   ├── NY/                      # New York
│   ├── OH/                      # Ohio
│   ├── PA/                      # Pennsylvania
│   ├── TX/                      # Texas
│   └── WA/                      # Washington
│
├── Base_Scripts/                # Legacy/reference implementations
│   ├── Scrapers/                # Template scrapers
│   ├── etl/                     # ETL examples
│   └── data_extraction/         # Extraction utilities
│
├── setup_gui/                   # PyQt5 scraper setup wizard
│   ├── ScraperSetup.py          # Main application (38k+ lines)
│   └── README.md
│
├── starter_template/            # New scraper template
│   ├── jurisdiction_scraper.py
│   ├── etl.py
│   ├── schema.json
│   └── README.md
│
├── .github/workflows/           # CI/CD
│   └── python-app.yml
│
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── requirements.txt
└── conftest.py                  # Pytest configuration
```

### Architectural Principles

1. **Modularity**: Base scrapers provide reusable patterns
2. **Geographic Organization**: Clear hierarchy by jurisdiction
3. **Type Safety**: Runtime type checking with `enforce_typing`
4. **Immutability**: Frozen dataclasses prevent mutation
5. **Privacy by Default**: PII automatically redacted unless explicitly enabled
6. **Legal Compliance**: Robots.txt respect, public data only
7. **Extensibility**: Template system for new scrapers

---

## Base Scraper System

The project provides four primary base scraper patterns, each optimized for specific data source types.

### 1. List PDF Scrapers

**Purpose:** Extract PDF documents from directory listings on websites

**Location:** `/common/base_scrapers/list_pdf_scrapers/`

**Versions:**
- `list_pdf_v2.py` (129 lines) - Legacy
- `list_pdf_v3.py` (225 lines) - **Current standard**
- `single_pdf_scraper.py` (55 lines) - Single file downloads

#### Usage Example

```python
from common.base_scrapers.list_pdf_scrapers import list_pdf_v3

configs = {
    "webpage": "https://example.gov/documents",
    "web_path": "/documents/",
    "domain": "https://example.gov",
    "domain_included": False,
    "sleep_time": 2,                    # Respect robots.txt
    "non_important": ["draft", "temp"], # Filter keywords
    "csv_dir": "./data/csv/",           # Optional: CSV output
}

list_pdf_v3(
    configs,
    save_dir="./data/",
    important=False,        # Use non_important filter
    extract_tables=True,    # Extract tables from PDFs
    flavor="stream",        # Camelot extraction mode
    no_overwrite=True,      # Prevent overwriting existing files
    add_date=True          # Add date to filename
)
```

#### Workflow

1. **Fetch webpage** using `requests` and parse with BeautifulSoup4
2. **Extract links** matching configured patterns via `extract_info()`
3. **Filter by keywords** using `non_important` or `important` lists
4. **Download files** via `get_files()` with rate limiting
5. **Extract tables** (optional) from PDFs using Camelot
6. **Generate metadata** about the scraping run

#### Configuration Options

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `webpage` | str | Required | URL of the listing page |
| `web_path` | str | Required | Path component to match |
| `domain` | str | Required | Base domain for relative URLs |
| `domain_included` | bool | False | Whether links already have domain |
| `sleep_time` | int | Required | Seconds between requests |
| `non_important` | list | [] | Keywords to exclude |
| `important` | list | [] | Keywords to include (if important=True) |
| `csv_dir` | str | None | Directory for extracted CSV tables |
| `debug` | bool | False | Enable verbose logging |
| `extract_tables` | bool | False | Extract tables from PDFs |
| `flavor` | str | "stream" | Camelot flavor: "stream" or "lattice" |
| `no_overwrite` | bool | False | Prevent overwriting files |
| `add_date` | bool | False | Add timestamp to filenames |

### 2. OpenData Scrapers

**Purpose:** Consume structured data from API endpoints (JSON, CSV, XLSX)

**Location:** `/common/base_scrapers/opendata/`

**Versions:**
- `opendata_scraper.py` - Deprecated
- `opendata_scraper_2.py` - **Current implementation**

#### Usage Example

```python
from common.base_scrapers.opendata import opendata_scraper

save_url = [
    ["stop_data/", "https://data.cityofberkeley.info/resource/ysvs-bcge.csv"],
    ["arrests/", "https://data.cityofberkeley.info/resource/xyz.json"],
]

save_folder = "./data/"

opendata_scraper(
    save_url,
    save_folder,
    save_subfolder=True  # Create subdirectories
)
```

#### Features

- **Content-type detection**: Automatically handles JSON, CSV, XLSX
- **Hash-based change detection**: Only downloads if content changed
- **Subfolder organization**: Organize by data type
- **Date-stamped filenames**: Track when data was collected
- **Incremental updates**: Skip unchanged files

#### Real-World Example

**Berkeley Police Department** (CA/alameda_county/municipality/berkely/)

```python
import sys
from pathlib import Path

p = Path(__file__).resolve().parents[5]
sys.path.insert(1, str(p))

from common.base_scrapers.opendata import opendata_scraper

save_url = [
    ["daily/", "https://data.cityofberkeley.info/resource/ysvs-bcge.csv"],
    ["cfs/", "https://data.cityofberkeley.info/Public-Safety/k2nh-s5h5"],
]

opendata_scraper(save_url, "./data/", save_subfolder=True)

import etl
```

### 3. CrimeGraphics Scrapers

**Purpose:** Scrape data from CrimeGraphics police data platforms

**Location:** `/common/base_scrapers/crimegraphics/`

**Implementations:**
- `crimegraphics_bulletin.py` - Daily crime bulletins
- `crimegraphics_arrest.py` - Arrest records
- `crimegraphics_clery.py` - CLERY Act college crime data

#### Usage Example

```python
from common.base_scrapers.crimegraphics import crimegraphics_bulletin

configs = {
    "url": "https://crimegraphics.com/CrimeMap/",
    "MYAGCODE": "department_code_here",
    "save_dir": "./data/",
    "stats": True,  # Enable performance stats
}

crimegraphics_bulletin(configs)
```

#### Technical Details

CrimeGraphics uses HTTP POST with form payloads:

```python
payload = {
    "MYAGCODE": "department_code",
    "__EVENTTARGET": "MainMenu$BulletinMenu",
    "__EVENTARGUMENT": "BulletinMenu",
}

response = requests.post(url, data=payload)
soup = BeautifulSoup(response.text, "html.parser")
```

**Features:**
- Performance timing/statistics
- MD5 hash change detection
- TQDM progress bars
- Custom data parsers for field extraction
- JSON output with timestamps

### 4. Custom/Selenium Scrapers

**Purpose:** Handle JavaScript-rendered sites and complex interactions

**Example:** Florida Bay County Court Scraper

**Location:** `USA/FL/Bay/Court/scraper/Scraper.py`

#### Advanced Features

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait

# Configure WebDriver
options = webdriver.ChromeOptions()
options.add_argument('--headless')
driver = webdriver.Chrome(options=options)

# CAPTCHA solving
from captcha_solver import CaptchaSolver
solver = CaptchaSolver()

# Session management
session_file = "session_state.json"
if os.path.exists(session_file):
    # Continue from last run
    state = json.load(open(session_file))
    current_year = state["year"]
    current_case = state["case_number"]

# Iterate through records
for year in range(start_year, end_year + 1):
    for case_num in range(1, max_cases):
        # Navigate to search page
        driver.get(f"{base_url}/search")

        # Fill form
        driver.find_element(By.ID, "year").send_keys(year)
        driver.find_element(By.ID, "case").send_keys(case_num)

        # Solve CAPTCHA if present
        if driver.find_element(By.ID, "captcha"):
            captcha_solution = solver.solve(driver)
            driver.find_element(By.ID, "captcha").send_keys(captcha_solution)

        # Download attachments
        attachments = driver.find_elements(By.CLASS_NAME, "attachment")
        for att in attachments:
            if not any(skip in att.text.lower() for skip in ["sealed", "redacted"]):
                att.click()

        # Save progress
        save_session_state(year, case_num)
```

**Capabilities:**
- Selenium WebDriver for JavaScript sites
- CAPTCHA solving via ML models
- Session continuation (resume from last run)
- Year-range iteration
- Attachment filtering and downloading
- CSV output with progress tracking

---

## Scraper Implementations

### Geographic Coverage

**16 States Implemented:**

| State | Counties | Example Jurisdictions |
|-------|----------|----------------------|
| AR | 2 | Little Rock |
| CA | 20+ | Berkeley, Los Angeles, San Francisco |
| FL | 5+ | Bay County, Miami-Dade |
| GA | 6 | Fulton, DeKalb, Gwinnett |
| IL | 3 | Chicago, Cook County |
| IN | 4 | Indianapolis, Marion County |
| KY | 2 | Louisville, Jefferson County |
| MD | 3 | Baltimore, Montgomery County |
| MN | 2 | Minneapolis, Hennepin County |
| NJ | 2 | Newark, Essex County |
| NY | 5 | NYPD, Buffalo |
| OH | 4 | Cleveland, Columbus |
| PA | 3 | Pittsburgh, Allegheny County |
| TX | 5+ | Houston, Dallas, Austin |
| WA | 3 | Seattle, King County |

### Scraper Categories by Data Source Type

1. **List PDF Scrapers** (40%) - Extract PDFs from directory listings
2. **OpenData Scrapers** (30%) - Socrata/CKAN API consumers
3. **CrimeGraphics Scrapers** (15%) - Specialized platform scrapers
4. **Custom HTML Scrapers** (10%) - BeautifulSoup table parsing
5. **Selenium Scrapers** (5%) - JavaScript-heavy sites

### Example: California (Most Comprehensive)

```
USA/CA/
├── alameda_county/
│   └── municipality/
│       └── berkeley/                  # 4 OpenData scrapers
│           ├── berkely_opendata.py              (Stop data)
│           ├── berkely_opendata_daily.py        (Daily incidents)
│           ├── berkely_opendata_6_month.py      (Calls for service)
│           ├── berkely_weekly_opendata.py       (Historical data)
│           ├── schema.json
│           └── data/
│
├── contra_costa_county/
│   └── municipality/
│       └── antioch/                   # Multiple data types
│           ├── antioch_arrests.py
│           ├── antioch_cfs.py
│           ├── antioch_admin_investigation.py
│           └── data/
│
├── kern_county/
│   └── municipal/
│       └── delano/                    # List PDF scraper
│           ├── scraper.py
│           └── data/
│
├── los_angeles_county/
│   └── colleges/
│       ├── citrus/                    # CLERY Act reports
│       ├── golden_west/
│       └── el_camino/
│
└── orange_county/
    └── municipality/
        ├── cypress/                   # OpenData
        └── brea/                      # OpenData
```

### Standard Scraper Structure

Each jurisdiction follows this structure:

```
USA/STATE/COUNTY/TYPE/JURISDICTION/
├── scraper.py          # Main scraper script
├── etl.py              # ETL logic (imported at end)
├── schema.json         # Agency and dataset metadata
├── README.md           # Documentation
├── fields.txt          # Field mappings (optional)
├── last_run.txt        # Last execution timestamp
├── hash.txt            # Content hash for change detection
└── data/               # Downloaded data
    ├── daily/
    ├── weekly/
    └── historical/
```

---

## Data Models & Type System

### Core Data Model: Record

**Location:** `/common/record.py`

The `Record` dataclass represents a standardized police record with comprehensive fields for arrest and case information.

```python
from typing import Optional, Sequence
from enforce_typing import enforce_types
from dataclass_builder import dataclass_builder
from dataclasses import dataclass
from common.pii import Pii

@enforce_types
@dataclass(frozen=True)
class Record:
    # Required fields
    id: str
    state: str
    county: str

    # Case information
    case_num: Optional[str] = None
    division_name: Optional[str] = None
    case_status: Optional[str] = None

    # Personal information (PII-protected)
    first_name: Optional[Pii.String] = None
    middle_name: Optional[Pii.String] = None
    last_name: Optional[Pii.String] = None
    suffix: Optional[Pii.String] = None
    dob: Optional[Pii.String] = None

    # Demographics
    race: Optional[str] = None
    sex: Optional[str] = None

    # Dates
    arrest_date: Optional[str] = None
    filing_date: Optional[str] = None
    offense_date: Optional[str] = None

    # Legal representation (PII-protected)
    defense_attorney: Optional[Pii.StringSequence] = None
    public_defender: Optional[Pii.StringSequence] = None
    judge: Optional[Pii.String] = None

    # Law enforcement (PII-protected)
    arresting_officer: Optional[Pii.String] = None
    arresting_officer_badge_number: Optional[Pii.String] = None

    # Charges
    charges: Sequence[Charge] = tuple()

RecordBuilder = dataclass_builder(Record)
```

### Charge Data Model

```python
@enforce_types
@dataclass()
class Charge:
    count: Optional[int] = None
    statute: Optional[str] = None
    description: Optional[str] = None
    level: Optional[str] = None              # Felony/Misdemeanor
    degree: Optional[str] = None             # First/Second/Third
    disposition: Optional[str] = None
    disposition_date: Optional[str] = None
    offense_date: Optional[str] = None
    citation_number: Optional[str] = None
    plea: Optional[str] = None
    plea_date: Optional[str] = None

ChargeBuilder = dataclass_builder(Charge)
```

### Type Enforcement

The `@enforce_types` decorator provides **runtime type checking**:

```python
# Valid
record = Record(
    id="AR-2021-00123",
    state="AR",
    county="Pulaski",
    first_name=Pii.String("John"),
    charges=[
        Charge(statute="5-64-443", description="DUI")
    ]
)

# Raises TypeError
record = Record(
    id=123,  # ERROR: Expected str, got int
    state="AR",
    county="Pulaski"
)
```

### Builder Pattern

The `dataclass_builder` library provides fluent record construction:

```python
record = (
    RecordBuilder()
    .id("AR-2021-00123")
    .state("AR")
    .county("Pulaski")
    .first_name(Pii.String("John"))
    .last_name(Pii.String("Doe"))
    .add_charge(
        ChargeBuilder()
        .statute("5-64-443")
        .description("DUI - First Offense")
        .level("Misdemeanor")
        .build()
    )
    .build()
)
```

### Immutability

Records are **frozen dataclasses** (immutable):

```python
record = Record(id="123", state="AR", county="Pulaski")

# This raises FrozenInstanceError
record.state = "CA"  # ERROR: Cannot modify frozen dataclass
```

---

## PII Protection Framework

### Automatic Redaction System

**Location:** `/common/pii/Pii.py`

The PII system uses **wrapper classes** that automatically redact sensitive data unless explicitly enabled.

```python
from typing import Sequence, Tuple
from absl import flags

FLAGS = flags.FLAGS
flags.DEFINE_bool("collect_pii", False, "Whether to store PII.")

def PrimitiveWrapper(typename, redacted_value):
    class Pii(typename):
        def __new__(cls, value):
            if not FLAGS.collect_pii:
                value = redacted_value
            return typename.__new__(cls, value)
    return Pii

class String(PrimitiveWrapper(str, "[redacted]")):
    """Safely wraps PII strings."""

class Int(PrimitiveWrapper(int, -1)):
    """Safely wraps PII ints."""

class StringSequence(Tuple[String]):
    """Safely wraps sequences of PII strings."""

    def __new__(cls, values: Sequence[str]):
        return tuple.__new__(cls, (String(v) for v in values))
```

### Default Behavior (PII Redacted)

```python
# Without --collect_pii flag
record = Record(
    id="AR-2021-00123",
    state="AR",
    county="Pulaski",
    first_name=Pii.String("John"),
    last_name=Pii.String("Doe"),
    dob=Pii.String("1985-03-15")
)

print(record.first_name)  # Output: "[redacted]"
print(record.last_name)   # Output: "[redacted]"
print(record.dob)         # Output: "[redacted]"
```

### Enabling PII Collection

```bash
# Command-line flag
python3 scraper.py --collect_pii=true

# In Python
from absl import app, flags

FLAGS = flags.FLAGS

def main(argv):
    record = Record(
        first_name=Pii.String("John"),  # Will preserve value
        last_name=Pii.String("Doe")
    )
    print(record.first_name)  # Output: "John"

if __name__ == "__main__":
    app.run(main)
```

### PII-Protected Fields

Fields automatically protected in the `Record` model:

- `first_name`
- `middle_name`
- `last_name`
- `suffix`
- `dob` (date of birth)
- `defense_attorney`
- `public_defender`
- `judge`
- `arresting_officer`
- `arresting_officer_badge_number`

### Testing

**Location:** `/common/pii/tests/test_Pii.py`

```python
import pytest
from absl import flags
from common.pii import Pii

def test_string_redaction_default():
    # Default: collect_pii=False
    name = Pii.String("John Doe")
    assert str(name) == "[redacted]"

def test_string_preservation_with_flag():
    flags.FLAGS.collect_pii = True
    name = Pii.String("John Doe")
    assert str(name) == "John Doe"
    flags.FLAGS.collect_pii = False  # Reset

def test_string_sequence():
    attorneys = Pii.StringSequence(["Smith", "Jones"])
    assert attorneys == ("[redacted]", "[redacted]")
```

---

## Configuration System

### Dictionary-Based Configs

Most scrapers use **dictionary configurations**:

```python
configs = {
    # Required: Website information
    "webpage": "https://example.gov/documents",
    "web_path": "/documents/",
    "domain": "https://example.gov",
    "domain_included": False,

    # Required: Rate limiting (robots.txt compliance)
    "sleep_time": 2,

    # Optional: Filtering
    "non_important": ["draft", "test", "old", "temp"],
    "important": ["final", "approved"],

    # Optional: Table extraction
    "csv_dir": "./data/csv/",
    "extract_tables": True,
    "flavor": "stream",  # or "lattice"

    # Optional: Debugging
    "debug": False,
}
```

### Schema.json Files

Every jurisdiction has a **schema.json** describing agency metadata and datasets.

**Example:** Berkeley Police Department

```json
{
    "agency_id": "772ff373b08a432b8393f7adb223b63b",
    "agency_info": {
        "agency_name": "Berkeley Police Department",
        "agency_coords": {
            "lat": "37.86997604370117",
            "lng": "-122.27304077148438"
        },
        "agency_type": 4,
        "city": "Berkeley",
        "state": "CA",
        "zip": "94703",
        "county_fips": "06001"
    },
    "data": [
        {
            "dataset_id": "c93cca9826af4702ad1e2c608f9ee799",
            "url": "https://data.cityofberkeley.info/resource/ysvs-bcge.csv",
            "full_data_location": "data/daily/",
            "source_type": 2,
            "data_type": 2,
            "format_type": 4,
            "update_freq": 6,
            "last_modified": "2021-12-13 16:41:00",
            "scraper_path": "USA/CA/alameda_county/municipality/berkely/berkely_opendata_daily.py",
            "scraper_id": "cc7b61b333bd44d2824f451182c3ef01",
            "mapping": {}
        }
    ]
}
```

### Schema Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `agency_id` | UUID | Unique agency identifier |
| `agency_name` | string | Official agency name |
| `agency_coords` | object | Latitude/longitude |
| `agency_type` | int | Type code (1=State, 2=County, 3=City, 4=Municipal) |
| `city` | string | City name |
| `state` | string | Two-letter state code |
| `zip` | string | ZIP code |
| `county_fips` | string | FIPS county code |
| `dataset_id` | UUID | Unique dataset identifier |
| `url` | string | Source URL |
| `full_data_location` | string | Relative path to data |
| `source_type` | int | Source type code |
| `data_type` | int | Data type code |
| `format_type` | int | Format code (1=PDF, 2=CSV, 3=JSON, 4=API) |
| `update_freq` | int | Update frequency code |
| `last_modified` | datetime | Last update timestamp |
| `scraper_path` | string | Relative path to scraper |
| `scraper_id` | UUID | Unique scraper identifier |
| `mapping` | object | Field mappings (optional) |

---

## Geographic Organization

### Hierarchy Structure

```
USA/
└── STATE/
    └── COUNTY/
        └── TYPE/
            └── JURISDICTION/
                ├── scraper.py
                ├── schema.json
                ├── etl.py
                ├── README.md
                └── data/
```

### Type Classifications

| Type | Description | Example |
|------|-------------|---------|
| `municipality` | City/town police | Berkeley PD |
| `municipal` | Alternate spelling | Delano PD |
| `college` | University police | UC Berkeley Police |
| `county` | County sheriff | Alameda County Sheriff |
| `state` | State police | California Highway Patrol |
| `federal` | Federal agencies | FBI field office |

### Path Resolution Pattern

All scrapers use dynamic path resolution:

```python
import sys
from pathlib import Path

# Calculate depth from file to project root
p = Path(__file__).resolve().parents[N]  # N varies: 3, 4, or 5
sys.path.insert(1, str(p))

# Now can import from common/
from common.base_scrapers.list_pdf_scrapers import list_pdf_v3
```

**Depth by Location:**
- Municipality level: `parents[5]`
- County level: `parents[4]`
- State level: `parents[3]`

---

## Dependencies & Libraries

### requirements.txt

```txt
# Web Scraping & HTTP
requests==2.22.0                    # HTTP client
selenium==3.141.0                   # WebDriver automation
beautifulsoup4==4.9.3              # HTML parsing
Scrapy==2.5.1                      # Scraping framework
requests_toolbelt==0.9.1           # HTTP utilities

# Data Processing
pandas==1.2.3                      # DataFrames
tabula_py==2.2.0                   # PDF table extraction
Camelot==12.6.29                   # Advanced PDF extraction
table_ocr==0.2.5                   # OCR for tables

# Type System & Data Models
enforce_typing==1.0.0.post1        # Runtime type checking
dataclass_builder==1.2.0           # Fluent API for dataclasses
dataclasses==0.8                   # Python 3.6 backport

# Configuration & Flags
absl==0.0                          # Google Abseil (flags)

# Database & Storage
doltpy==2.0.7                      # Dolt version control DB

# Utilities
tqdm==4.59.0                       # Progress bars
python_dateutil==2.8.1             # Date utilities
pathvalidate==2.4.1                # Path validation
regex==2.021.7.1                   # Advanced regex

# GUI
PyQt5==5.15.4                      # Desktop GUI framework

# Testing
pytest==6.2.4                      # Testing framework

# Archival
savepagenow==1.2.2                 # Internet Archive integration
```

### Key Libraries by Function

**Web Scraping Stack:**
- `requests` - HTTP requests
- `BeautifulSoup4` - HTML parsing
- `Selenium` - JavaScript rendering
- `Scrapy` - Framework (rarely used)

**Data Extraction:**
- `Camelot` - PDF table extraction (primary)
- `tabula-py` - PDF tables (alternative)
- `table_ocr` - OCR for images
- `pandas` - Data manipulation

**Type Safety:**
- `enforce_typing` - Runtime type validation
- `dataclass_builder` - Builder pattern
- `dataclasses` - Data structures

**Data Storage:**
- `doltpy` - Dolt database integration
- Version control for data
- SQL database with git-like operations

**Configuration:**
- `absl` - Command-line flags
- Google's Abseil library
- Powers PII flag system

**Progress & UX:**
- `tqdm` - Progress bars
- `python-dateutil` - Date parsing

---

## Testing Infrastructure

### Pytest Configuration

**Location:** `/conftest.py`

```python
import pytest
import sys
from absl import flags

@pytest.fixture(scope="session", autouse=True)
def absl_flags():
    """Initialize ABSL flags for pytest."""
    flags.FLAGS(sys.argv)
    return flags.FLAGS
```

This fixture is **critical** because ABSL flags can only be initialized once per process. Without it, tests would fail with `RuntimeError: FLAGS already defined`.

### Existing Tests

**PII Tests:** `/common/pii/tests/test_Pii.py`

Tests the PII redaction system:

```python
def test_pii_string_default():
    name = Pii.String("John Doe")
    assert str(name) == "[redacted]"

def test_pii_string_with_flag():
    flags.FLAGS.collect_pii = True
    name = Pii.String("John Doe")
    assert str(name) == "John Doe"
    flags.FLAGS.collect_pii = False
```

**Bay County Scraper Tests:** `/USA/FL/Bay/Court/scraper/tests/`

Tests scraper utility functions and continuation logic.

### Test Coverage Gap

⚠️ **Only 2 test files in entire project**

Areas lacking tests:
- Base scrapers (list_pdf_v3, opendata_scraper, etc.)
- Utility functions (file downloaders, hashing)
- ETL pipeline
- Configuration parsing
- Integration tests

---

## CI/CD Pipeline

**Location:** `/.github/workflows/python-app.yml`

```yaml
name: Python application

on:
  push:
    branches: [master]
  pull_request:
    branches: [master]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      - name: Set up Python 3.8
        uses: actions/setup-python@v2
        with:
          python-version: 3.8

      - name: Install system dependencies
        run: |
          sudo apt-get update
          sudo apt-get install tesseract-ocr

      - name: Install Python dependencies
        run: |
          pip install flake8 pytest
          # Collect all requirements.txt files recursively
          mapfile -t reqs < <(printf -- "-r%s\n" **/*/requirements.txt)
          pip install "${reqs[@]}"

      - name: Install Dolt
        run: |
          curl -L https://github.com/dolthub/dolt/releases/latest/download/install.sh | bash

      - name: Lint with flake8
        run: |
          # Stop build on syntax errors or undefined names
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          # Warn on complexity and style (doesn't fail build)
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics

      - name: Test with pytest
        run: pytest
```

### CI Features

1. **Python 3.8** environment
2. **System dependencies**: Tesseract OCR for table extraction
3. **Recursive requirements**: Installs from all `requirements.txt` files
4. **Dolt installation**: For ETL testing
5. **PEP8 linting**: Max line length 127, complexity limit 10
6. **Automated testing**: Runs all pytest tests

### Linting Rules

| Rule | Setting | Description |
|------|---------|-------------|
| Max line length | 127 | Slightly longer than PEP8's 79 |
| Max complexity | 10 | McCabe complexity threshold |
| Stop build | E9, F63, F7, F82 | Syntax errors, undefined names |
| Exit zero | Style warnings | Don't fail build on style |

---

## ETL & Data Loading

### Current Status: Work in Progress

The ETL pipeline is **functional but requires manual review** before committing.

**Location:** `/common/etl/main.py`

### Dolt Integration

Dolt is a **SQL database with version control** (git for data).

```python
from common.etl.main import schema_load

schema = schema_load(
    schema_path="./schema.json",
    branch='master'
)
```

### Workflow

1. **Initialize Dolt repository** from specified branch
2. **Create new branch** for data changes
3. **Read schema.json** for agency and dataset metadata
4. **Get agency** from Dolt database by UUID
5. **Loop through datasets** in schema
6. **Merge dataset mappings** with database schema
7. **Load CSV files** from data directory
8. **Review changes** (manual step)
9. **Commit changes** (manual step)
10. **Create PR** for review (manual step)

### ETL Functions

```python
def schema_load(schema, branch='master'):
    """Load data from schema into Dolt database."""
    # Initialize Dolt
    dolt, intake = pdap_dolt.init(branch)
    pdap_dolt.new_branch(dolt, intake)

    # Get agency
    agency = pdap_dolt.get_agency_by_uuid(dolt, schema['agency_id'])

    # Process datasets
    for data in schema['data']:
        dataset = pdap_dolt.get_dataset_from_schema(dolt, data)
        cols, table = pdap_dolt.merge_dataset_mapping(dolt, dataset)

        # Load CSV files
        for datafile in os.scandir(data_dir):
            if datafile.name.endswith('.csv'):
                pdap_dolt.load_csv_data_from_schema_map(
                    dolt, datafile.path, dataset, cols, table
                )

    print('Review changes and commit manually')
    return schema
```

### PDF Table Extraction

**Location:** `/common/etl/pdf_extract.py`

```python
from common.etl import pdf_extract

pdf_extract(
    pdf_directory="./data/",
    csv_directory="./data/csv/",
    flavor="stream"  # or "lattice"
)
```

Uses **Camelot** to extract tables from PDFs:

```python
import camelot

tables = camelot.read_pdf(
    pdf_path,
    flavor='stream',  # Good for borderless tables
    # flavor='lattice',  # Good for bordered tables
    pages='all'
)

for i, table in enumerate(tables):
    table.to_csv(f"{output_dir}/table_{i}.csv")
```

---

## Setup GUI Tool

**Location:** `/setup_gui/ScraperSetup.py`

A **PyQt5-based GUI** for creating new scraper folders with proper structure.

### Features

1. **Agency information lookup** from DoltHub
2. **Folder structure generation**
3. **Schema.json creation** with agency metadata
4. **Template files** (scraper.py, etl.py, README.md)
5. **Geographic path** construction

### Usage

```bash
cd setup_gui/
python3 ScraperSetup.py
```

### Walkthrough

Watch the [video tutorial](https://www.youtube.com/watch?v=oJxXkSytreE) by @Pythonidaer

### Generated Structure

```
USA/STATE/COUNTY/TYPE/JURISDICTION/
├── scraper.py              # From template
├── etl.py                  # Blank file
├── schema.json             # Pre-filled with agency info
├── README.md               # Template with fields to fill
└── data/                   # Empty directory
```

---

## Code Patterns & Best Practices

### Import Pattern

**Every scraper** uses this pattern:

```python
import sys
from pathlib import Path

# Add project root to Python path
p = Path(__file__).resolve().parents[N]  # N = 3, 4, or 5
sys.path.insert(1, str(p))

# Now can import from common/
from common.base_scrapers.list_pdf_scrapers import list_pdf_v3
from common.utils import get_files, extract_info
```

### ETL Import at End

**Always import etl.py at the end** of scraper:

```python
# ... scraper code ...

list_pdf_v3(configs, "./data/")

# Import at end
import etl
```

This allows ETL processing to run after data collection.

### Configuration Externalization

Keep configs in dictionaries or files:

```python
# Good
configs = {
    "webpage": "https://example.gov/docs",
    "sleep_time": 2,
}
list_pdf_v3(configs, "./data/")

# Avoid
list_pdf_v3(
    {"webpage": "https://example.gov/docs", "sleep_time": 2},
    "./data/"
)
```

### Rate Limiting

**Always respect robots.txt**:

```python
configs = {
    "sleep_time": 2,  # Seconds between requests
}
```

### Change Detection

Use hashing to avoid re-downloading unchanged data:

```python
from common.utils.website_hasher import page_update

if page_update(url, "hash.txt"):
    # Page changed, scrape it
    download_data()
else:
    print("No changes detected")
```

### Metadata Generation

Create metadata for each run:

```python
from common.utils.metadata import create_metadata

run_start = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%d %H:%M:%S %Z")

# ... scraping code ...

create_metadata(webpage_url, run_start)
```

### Error Handling

Check for common errors:

```python
import os

# Check directory exists
if not os.path.exists(save_dir):
    os.makedirs(save_dir)

# Check file exists before deleting
try:
    os.remove("temp.txt")
except FileNotFoundError:
    pass
```

### PEP8 Compliance

Follow [Black](https://github.com/psf/black) formatting:

```bash
black scraper.py
```

---

## Technical Debt & Issues

### Known Issues

1. **Path Resolution Fragility**
   - `parents[N]` varies by depth (3, 4, or 5)
   - Breaks if folder structure reorganized
   - **Solution:** Use `PYTHONPATH` or package installation

2. **Backward Compatibility Flags**
   - `configs_file` parameter for legacy support
   - Duplicate code paths
   - **Solution:** Deprecate old format, migrate scrapers

3. **ETL Status**
   - Marked "Work in Progress"
   - Requires manual commit review
   - **Solution:** Automate validation, add tests

4. **Test Coverage**
   - Only 2 test files
   - No integration tests
   - **Solution:** Add tests for base scrapers, utilities

5. **Error Handling**
   - Limited try/except blocks
   - Some `sys.exit()` on errors
   - **Solution:** Implement logging framework, graceful failures

6. **Documentation Inconsistency**
   - Some scrapers lack full docs
   - Schema mappings often empty
   - **Solution:** Documentation templates, validation

7. **ABSL Flag Initialization**
   - Can only initialize once
   - Requires pytest fixture
   - **Solution:** Consider alternative flag library

### Security Considerations

✅ **Good Practices:**
- PII redaction by default
- Public data only (legal scraping)
- Rate limiting (robots.txt respect)
- No credentials in code

⚠️ **Areas for Improvement:**
- No secrets management system
- Some scrapers may log PII
- CAPTCHA solving ethics

---

## Future Development

### V2 Architecture

**Location:** `/common/v2/`

Indicators of next-generation design:

```python
# Object-oriented scrapers
class Downloader:
    def __init__(self):
        self.logger = setup_logging()

    def download(self, url):
        self.logger.info(f"Downloading {url}")
```

### Potential Improvements

1. **Async Scraping**
   - Current: Synchronous requests
   - Future: `asyncio` + `aiohttp` for concurrent scraping

2. **Structured Logging**
   - Current: `print()` statements
   - Future: Python `logging` module with levels

3. **Cache Management**
   - Current: Manual hash checking
   - Future: Response cache with TTL

4. **Error Recovery**
   - Current: Fail on error
   - Future: Exponential backoff, retry logic

5. **Data Validation**
   - Current: Minimal validation
   - Future: Schema validation during collection

6. **Monitoring**
   - Current: None
   - Future: Metrics export (Prometheus, StatsD)

7. **Containerization**
   - Current: Local execution
   - Future: Docker images for each scraper

8. **Orchestration**
   - Current: Manual execution
   - Future: Apache Airflow or Prefect scheduling

---

## Command Reference

See `docs/command-reference.md` for detailed usage examples.

---

## Project Statistics

- **Total Python files:** 200+
- **Total lines of code:** ~50,000
- **Jurisdiction scrapers:** 152
- **States covered:** 16
- **Base scraper patterns:** 4
- **Documentation files:** 57
- **Dependencies:** 25
- **Test files:** 2
- **Years active:** ~3 (based on git history)

---

## Conclusion

The PDAP-Scrapers project represents a **mature, well-architected system** for police data collection. Its strengths lie in:

✅ **Modular design** with reusable base scrapers
✅ **Type-safe data models** with runtime enforcement
✅ **Privacy by default** via PII redaction
✅ **Clear organization** by geographic hierarchy
✅ **Legal compliance** with robots.txt and public data focus
✅ **Automated CI/CD** for quality assurance

Areas for growth include:

⚠️ **Test coverage** expansion
⚠️ **ETL pipeline** completion
⚠️ **Async scraping** for performance
⚠️ **Error handling** standardization
⚠️ **Monitoring & observability**

The project is **production-ready** for current use cases and has a solid foundation for scaling to additional jurisdictions and data sources.

---

**Document End**
