# PDAP-Scrapers Documentation Index

**Version:** 1.0
**Last Updated:** 2025-11-16
**Project:** Police Data Accessibility Project - Web Scrapers

---

## Quick Links

- **Main Project:** [PDAP.io](https://pdap.io)
- **Documentation:** [docs.pdap.io](https://docs.pdap.io)
- **Repository:** [GitHub](https://github.com/Police-Data-Accessibility-Project/PDAP-Scrapers)
- **Datasets:** [DoltHub](https://www.dolthub.com/repositories/pdap/datasets)
- **Discord:** [Community Chat](https://discord.gg/wMqex8nKZJ)

---

## Documentation Structure

### Core Documentation

| Document | Description | Location |
|----------|-------------|----------|
| **Project README** | Main project overview, quick start | `/README.md` |
| **Contributing Guide** | How to write scrapers, contribution workflow | `/CONTRIBUTING.md` |
| **Claude Analysis** | Deep technical analysis and findings | `/claude.md` |
| **Command Reference** | Detailed command usage examples | `/docs/command-reference.md` |
| **Code of Conduct** | Community standards | `/CODE_OF_CONDUCT.md` |
| **Security Policy** | Security reporting and policies | `/SECURITY.md` |

### Language-Specific Documentation

| Language | Document | Description |
|----------|----------|-------------|
| German | `/docs/artikel-deutsch.md` | 2000-Wort-Artikel über das PDAP-Scrapers-Projekt |

---

## Base Scraper Documentation

### List PDF Scrapers

Extract PDF documents from directory listings.

| Document | Location |
|----------|----------|
| **List PDF README** | `/Base_Scripts/Scrapers/list_pdf_extractors/list_pdf_readme.md` |
| **Implementation v3** | `/common/base_scrapers/list_pdf_scrapers/list_pdf_v3.py` |
| **Implementation v2** | `/common/base_scrapers/list_pdf_scrapers/list_pdf_v2.py` |
| **Single PDF** | `/common/base_scrapers/list_pdf_scrapers/single_pdf_scraper.py` |

**Usage Examples:** See [Command Reference](/docs/command-reference.md#list-pdf-scrapers)

### OpenData Scrapers

Consume structured data from API endpoints (JSON, CSV, XLSX).

| Document | Location |
|----------|----------|
| **Implementation v2** | `/common/base_scrapers/opendata/opendata_scraper_2.py` |
| **Implementation v1** | `/common/base_scrapers/opendata/opendata_scraper.py` (deprecated) |

**Usage Examples:** See [Command Reference](/docs/command-reference.md#opendata-scrapers)

### CrimeGraphics Scrapers

Scrape data from CrimeGraphics police data platforms.

| Document | Location |
|----------|----------|
| **CrimeGraphics README** | `/Base_Scripts/Scrapers/crimegraphics/Crimegraphics_scraper_readme.md` |
| **Bulletin Scraper** | `/common/base_scrapers/crimegraphics/crimegraphics_bulletin.py` |
| **Arrest Scraper** | `/common/base_scrapers/crimegraphics/crimegraphics_arrest.py` |
| **CLERY Scraper** | `/common/base_scrapers/crimegraphics/crimegraphics_clery.py` |

**Usage Examples:** See [Command Reference](/docs/command-reference.md#crimegraphics-scrapers)

### CityProtect Scrapers

Scrape data from CityProtect crime mapping platforms.

| Document | Location |
|----------|----------|
| **CityProtect README** | `/Base_Scripts/Scrapers/cityprotect/cityprotect.md` |

---

## Template & Starter Documentation

| Document | Description | Location |
|----------|-------------|----------|
| **Starter Template** | Template for new scrapers | `/starter_template/` |
| **Schema Documentation** | Schema.json field reference | `/starter_template/schema_json_README.md` |
| **Setup GUI** | PyQt5 scraper setup wizard guide | `/setup_gui/README.md` |

---

## Jurisdiction Scrapers (by State)

### Arkansas (AR)

| Jurisdiction | Scraper Count | Location |
|--------------|---------------|----------|
| Little Rock | 2 | `/USA/AR/` |

### California (CA) - 20+ Counties

| County | Notable Jurisdictions | Location |
|--------|----------------------|----------|
| **Alameda** | Berkeley (4 scrapers) | `/USA/CA/alameda_county/` |
| **Contra Costa** | Antioch (3 scrapers) | `/USA/CA/contra_costa_county/` |
| **Kern** | Delano | `/USA/CA/kern_county/` |
| **Los Angeles** | Multiple colleges | `/USA/CA/los_angeles_county/` |
| **Orange** | Cypress, Brea | `/USA/CA/orange_county/` |
| **San Diego** | Multiple agencies | `/USA/CA/san_diego_county/` |

[See full California documentation](/USA/CA/README.md)

### Florida (FL)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| **Bay** | Bay County Court (advanced Selenium scraper) | `/USA/FL/Bay/` |
| **Miami-Dade** | Multiple agencies | `/USA/FL/miami_dade_county/` |

### Georgia (GA)

| County | Location |
|--------|----------|
| Carroll, Cobb, DeKalb, Fulton, Gwinnett, Whitfield | `/USA/GA/` |

### Illinois (IL)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Cook | Chicago PD | `/USA/IL/cook_county/` |

### Indiana (IN)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Marion | Indianapolis | `/USA/IN/marion_county/` |

### Kentucky (KY)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Jefferson | Louisville | `/USA/KY/jefferson_county/` |

### Maryland (MD)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Baltimore, Montgomery | Multiple agencies | `/USA/MD/` |

### Minnesota (MN)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Hennepin | Minneapolis | `/USA/MN/hennepin_county/` |

### New Jersey (NJ)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Essex | Newark | `/USA/NJ/essex_county/` |

### New York (NY)

| Jurisdiction | Location |
|--------------|----------|
| NYPD, Buffalo | `/USA/NY/` |

### Ohio (OH)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Cuyahoga, Franklin | Cleveland, Columbus | `/USA/OH/` |

### Pennsylvania (PA)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Allegheny | Pittsburgh | `/USA/PA/allegheny_county/` |

### Texas (TX)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| Harris, Dallas | Houston, Dallas | `/USA/TX/` |

### Washington (WA)

| County | Jurisdictions | Location |
|--------|---------------|----------|
| King | Seattle | `/USA/WA/king_county/` |

---

## Utility Documentation

### File Downloaders

| Utility | Location |
|---------|----------|
| **Main Downloader** | `/common/utils/file_downloaders/downloaders.py` |

### Website Hasher

Change detection via MD5 hashing.

| Utility | Location |
|---------|----------|
| **Page Update Checker** | `/common/utils/website_hasher/page_update.py` |

### Metadata Generation

| Utility | Location |
|---------|----------|
| **Metadata Creator** | `/common/utils/metadata.py` |

### List PDF Utilities

| Utility | Location |
|---------|----------|
| **Extract Info** | `/common/utils/list_pdf_utils/extract_info.py` |
| **Get Files** | `/common/utils/list_pdf_utils/get_files.py` |

---

## Data Models & ETL

### Core Data Models

| Model | Location |
|-------|----------|
| **Record & Charge** | `/common/record.py` |
| **PII Wrappers** | `/common/pii/Pii.py` |

### ETL Pipeline

| Component | Location |
|-----------|----------|
| **Main ETL** | `/common/etl/main.py` |
| **PDF Extraction** | `/common/etl/pdf_extract.py` |
| **Dolt Integration** | `/common/etl/pdap_dolt.py` |

---

## Testing

### Test Files

| Test Suite | Location |
|------------|----------|
| **PII Tests** | `/common/pii/tests/test_Pii.py` |
| **Bay County Tests** | `/USA/FL/Bay/Court/scraper/tests/` |

### Test Configuration

| File | Location |
|------|----------|
| **Pytest Config** | `/conftest.py` |

---

## CI/CD

| Component | Location |
|-----------|----------|
| **GitHub Actions** | `/.github/workflows/python-app.yml` |

**Features:**
- Python 3.8 testing
- PEP8 linting (flake8)
- Pytest execution
- Tesseract OCR installation
- Dolt database setup

---

## Development Tools

### Setup GUI

**Location:** `/setup_gui/`

Interactive PyQt5 application for creating new scraper folders.

**Tutorial:** [Video walkthrough](https://www.youtube.com/watch?v=oJxXkSytreE) by @Pythonidaer

**Usage:**
```bash
cd setup_gui/
python3 ScraperSetup.py
```

### Requirements

| File | Location | Purpose |
|------|----------|---------|
| **Main Requirements** | `/requirements.txt` | Project-wide dependencies |
| **Jurisdiction Requirements** | `USA/**/requirements.txt` | Scraper-specific dependencies |

---

## API Reference

### Base Scraper APIs

See [Command Reference](/docs/command-reference.md) for detailed API documentation and usage examples.

---

## Tutorials & Examples

### Writing Your First Scraper

1. Read [CONTRIBUTING.md](/CONTRIBUTING.md)
2. Use the [Setup GUI](/setup_gui/README.md)
3. Choose a [base scraper pattern](/docs/command-reference.md)
4. Review [real-world examples](/USA/)
5. Test locally
6. Submit a pull request

### Example Scrapers

| Complexity | Example | Location |
|------------|---------|----------|
| **Simple** | List PDF scraper | `/USA/CA/kern_county/municipal/delano/` |
| **Medium** | OpenData API | `/USA/CA/alameda_county/municipality/berkely/` |
| **Advanced** | Selenium + CAPTCHA | `/USA/FL/Bay/Court/scraper/` |

---

## External Resources

### Official PDAP Documentation

- **Main Docs:** https://docs.pdap.io/
- **Roadmap:** https://github.com/orgs/Police-Data-Accessibility-Project/projects/17
- **Legal Scraping:** https://docs.pdap.io/meta/legal/legal-data-scraping
- **Dataset Catalog:** https://docs.pdap.io/components/datasets/

### Datasets

- **DoltHub Repository:** https://www.dolthub.com/repositories/pdap/datasets
- **PostgreSQL Mirror:** https://docs.pdap.io/components/datasets/hadoop-datasets-mirror

### Community

- **Discord:** https://discord.gg/wMqex8nKZJ
- **GitHub Issues:** https://github.com/Police-Data-Accessibility-Project/PDAP-Scrapers/issues

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-16 | Initial comprehensive documentation |

---

## Contributing to Documentation

Found an error or want to improve the docs?

1. Edit the relevant markdown file
2. Follow the [contribution guide](/CONTRIBUTING.md)
3. Submit a pull request
4. Tag with `documentation` label

---

## License

This documentation is part of the PDAP-Scrapers project and follows the same license. See [LICENSE](/LICENSE) for details.

---

**Navigation:**
- [← Back to Main README](/README.md)
- [Command Reference →](/docs/command-reference.md)
- [Technical Analysis →](/claude.md)
