# Articles Data Scraping Repository

This repository contains automated web scraping scripts designed to extract articles from various energy and oil & gas industry websites. The scripts search for articles using specific keywords related to digital transformation, AI, automation, and technology in the energy sector.

## Overview

The repository includes 10 different scraping scripts, each targeting a specific energy industry website. All scripts are designed to search for articles containing technology-related keywords and extract comprehensive article data.

## Search Keywords

All scraping scripts search for articles containing the following keywords:
- `digital`
- `AI` / `artificial intelligence`
- `software`
- `automation`
- `artificial intelligence`
- `machine learning`
- `data`

## Scraping Approaches

The scripts use two different approaches depending on the website's complexity:

### Simple Scraping (Requests + BeautifulSoup)
- **Used for**: Energy Voice, World Oil
- **Technology**: Python `requests` library with `BeautifulSoup`
- **Advantages**: Lightweight, fast, low resource usage
- **Best for**: Websites with simple HTML structure and no anti-bot measures

### Advanced Scraping (Undetectable WebDriver)
- **Used for**: Energy-pedia, HartEnergy, JPT.SPE, OGN News, RigZone, BOE Report, Oilfield Technology, Upstream Online
- **Technology**: Selenium WebDriver with Chrome in headless mode
- **Features**: 
  - Undetectable browser automation
  - Handles JavaScript-rendered content
  - Bypasses basic anti-bot measures
  - Supports complex navigation and pagination
- **Best for**: Websites with dynamic content, complex search forms, or anti-scraping measures

## Target Websites

### 1. Energy-pedia.com
- **URL**: https://www.energy-pedia.com/
- **Notebook**: `energy-pedia-scraping.ipynb`
- **Approach**: Advanced (WebDriver)

### 2. HartEnergy.com
- **URL**: https://www.hartenergy.com
- **Notebook**: `HartEnergy-scraping.ipynb`
- **Approach**: Advanced (WebDriver)

### 3. JPT.SPE.org (Journal of Petroleum Technology)
- **URL**: https://jpt.spe.org/
- **Notebook**: `jpt-scraping.ipynb`
- **Approach**: Advanced (WebDriver)

### 4. OGN News (Oil & Gas News)
- **URL**: https://ognnews.com
- **Notebook**: `ogn-scraping.ipynb`
- **Approach**: Advanced (WebDriver)

### 5. RigZone.com
- **URL**: https://www.rigzone.com/news/search/
- **Notebook**: `rigzone-scraping.ipynb`
- **Approach**: Advanced (WebDriver)

### 6. Energy Voice
- **URL**: https://www.energyvoice.com
- **Notebook**: `scrapiing-energy-voice.ipynb`
- **Approach**: Simple (Requests)

### 7. BOE Report (Barrels of Oil Equivalent Report)
- **URL**: https://boereport.com
- **Notebook**: `scraping-boe-report.ipynb`
- **Approach**: Advanced (WebDriver)

### 8. Oilfield Technology
- **URL**: https://www.oilfieldtechnology.com
- **Notebook**: `scraping-olifeild-tech.ipynb`
- **Approach**: Advanced (WebDriver)

### 9. Upstream Online
- **URL**: https://www.upstreamonline.com
- **Notebook**: `scraping-usingWeb-upstream.ipynb`
- **Approach**: Advanced (WebDriver)

### 10. World Oil
- **URL**: https://worldoil.com/
- **Notebook**: `scraping-world-oil.ipynb`
- **Approach**: Simple (Requests)

## Data Structure

All scripts extract and save the following information for each article:

### CSV Columns
- **Title**: Article headline
- **Date**: Publication date
- **Source**: Website name
- **Keyword**: Search keyword that matched the article
- **URL**: Full article URL
- **Brief**: Article summary or first paragraph
- **Content**: Complete article content

### Combined Dataset
The repository includes a `combined_file.csv` which contains all scraped articles from all websites in a single dataset. This file provides:
- **Consolidated data** from all 10 websites
- **Unified format** for easy analysis
- **Complete coverage** of energy industry technology articles
- **Ready-to-use dataset** for research and analysis

## Technical Requirements

### Dependencies
- `selenium` - For browser automation (WebDriver scripts)
- `beautifulsoup4` - For HTML parsing
- `requests` - For HTTP requests (simple scripts)
- `webdriver-manager` - For automatic ChromeDriver management
- `csv` - For data export

### Browser Setup (WebDriver Scripts)
Chrome WebDriver runs in headless mode with anti-detection options:
- `--headless` - Run without browser window
- `--no-sandbox` - Disable sandbox for compatibility
- `--disable-dev-shm-usage` - Overcome limited resource problems

## Usage

1. Install required dependencies:
```bash
pip install selenium beautifulsoup4 requests webdriver-manager
```

2. Run individual Jupyter notebooks:
```bash
jupyter notebook [notebook-name].ipynb
```

3. Execute all cells to start scraping

4. Use the `combined_file.csv` for comprehensive analysis

## Output Files

- Individual CSV files for each website
- `combined_file.csv` - Consolidated dataset from all sources

## Disclaimer

This project is for educational and research purposes. Please respect the terms of service of each website and use reasonable scraping practices.
