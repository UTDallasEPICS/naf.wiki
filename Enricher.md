# 📝 Enricher

---
## 📌 Table of Contents

1. [Overview](#-overview)
2. [What has been done so far](#what-has-been-done-so-far)
3. [How to run it](#-how-to-run-it)
4. [What can the component do as of now](#what-can-the-component-do-as-of-now)
5. [How does the component work](#how-does-the-component-work)
6. [What needs to be done](#what-needs-to-be-done)

---

# 📖 Overview

Enricher is supposed to find missing information about NAF alumni that are already in their database.

---
#  What has been done so far

- Successfully finds the person of interest in Crawler and Analyzer table-
- Is able to search for the POI on LinkedIn and retreives the Linkedin profile link
- Is able to convert the HTML version of the Linkedin profiles to json in a file and store the information in the database. 

---
# 🛠️ How to run it

Step-by-step guide to set up the project locally.

#Run the typescript file
```bash
npx ts-node enricher.ts 
```
# Install dependencies

```bash
npm install 
npm install selenium-webdriver chromedriver pg dotenv cheerio

# TypeScript support (if not already installed)
npm install -D typescript ts-node @types/node @types/cheerio

# Intializing typescript configuration
npx tsc --init
```

# What can the component do as of now
- The component can search for a person in the `crawler_data` table to check if information already exists.
- It can search LinkedIn for a person using their full name and any additional details available (e.g., email, school, university) pulled from the `crawler_data` table.
- This use of data from the crawler is currently for **testing purposes only** — in the final version, a NAF employee will manually provide whatever identifying information is available. 
- If a matching person is found, the component returns 1 to 5 LinkedIn profile URLs.
- It then selects the **first profile URL**, scrapes the LinkedIn HTML page, converts it into structured JSON, and stores the extracted information in the `enricher_data` table.

# How does the component work
There are two main functions in `enricher.ts`:

- **`findInDb()`**: Searches for the person in the `crawler_data` table using basic SQL logic.
- **`findOnLinkedin()`**: Initiates a LinkedIn search using the Selenium headless browser. It calls `findLinkedinProfile()` to retrieve a list of possible profile URLs.

Currently, both functions need to be called individually.

Once a list of profile URLs is returned, the **first profile URL** is selected. This profile is then scraped using the `scrapeAndStoreProfile()` function from `LinkedinScraper.ts`.

During the scraping process:
- The raw HTML of the LinkedIn profile page is saved in the `enricher_pages` directory.
- The HTML is parsed and converted into JSON format, which is saved in the `enricher_json` directory.
- Extracted data is also inserted into the `enricher_data` table in the database.

To avoid being flagged or blocked by LinkedIn, the scraper includes several techniques that mimic human behavior while browsing in headless mode.

# What needs to be done
The Enricher component is currently in its skeletal form. Significant development and refinement are required to turn it into a fully functional and reliable module.

### Functional Improvements
- Currently, both core functions (`findInDb()` and `findOnLinkedin()`) must be manually triggered. Logic needs to be implemented so that:
  - The system checks the `crawler_data` table first.
  - Only if the person is **not found** in `crawler_data`, the script should proceed to search LinkedIn.
- Handle edge cases where multiple individuals have similar names to avoid incorrect matches from the `crawler_data`.

### LinkedIn Search Optimization
- At present, searching LinkedIn returns multiple potential profiles for the same person of interest (POI), but there is no way to determine which one is the correct match.
- A potential solution:
  - Scrape and store all returned profiles in the `enricher_data` table.
  - Allow NAF employees to manually review the profiles and select the most likely match using the information they already have.
- However, this approach may slow down performance. If a more efficient method can be developed to improve profile identification, it should be explored and implemented.

### Data Quality
- The HTML scraping currently results in a lot of missing or inaccurate data fields.
- Work on improving the scraping logic to extract more reliable and complete data.

### Final Notes
- Expect some false positives and incomplete data — this is inherent to scraping platforms like LinkedIn.
- Not every profile will be a perfect match, and a lot of data fields will inevitably be `null` or incorrect.
- The focus should be on optimizing the logic, improving reliability, and reducing inaccuracies as much as possible.

🙂 Don’t stress over perfection — just aim to make the Enricher as effective and efficient as possible.

