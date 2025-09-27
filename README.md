# Amazon Toys Scraper — README

> **Short:** This Python script scrapes Amazon search result pages for toys, extracting title, price, rating, rating count, "bought in past month" text, product URL and page number. It uses Selenium to render pages and BeautifulSoup to parse HTML, storing results in a Pandas DataFrame and (optionally) CSV files.

---

## Table of contents

1. Project overview
2. Files produced / Sample output
3. Requirements
4. Installation
5. How to run
6. Libraries used (and why)
7. Code walkthrough (key parts explained)
8. Output columns explained (mapping to your screenshot)
9. Notes, best practices & troubleshooting
10. Ideas for improvements
11. Legal & ethical reminder

---

## 1) Project overview

This project automates scraping of Amazon search result pages for the `toys` category. It iterates pages, waits for the results slot to load, extracts relevant fields from each product card, and saves the results in-memory to a list and finally to a CSV using Pandas.

You provided a script that visits multiple pages (`for page in range(1, 5)`), extracts product information, and demonstrates periodic partial saves and a driver restart strategy.

---

## 2) Files produced / Sample output

* `amazon_toys_scraped_partial.csv` — saved periodically (every 10 pages in code) as a backup during long runs.
* (intended) `amazon_toys_scraped.csv` — final full CSV (the code prints completion but does not write final CSV; see suggestions below).

Sample columns (matching your screenshot): `Title`, `Price`, `Rating`, `Rating Count`, `Past Month Bought`, `Product URL`, `Page Number`

---

## 3) Requirements

* Python 3.8+ (recommended)
* Google Chrome installed (matching your chromedriver version)
* Chromedriver executable available on PATH or provide its path to `Service()`

Python packages (install with pip):

```
pip install selenium beautifulsoup4 pandas lxml
```

---

## 4) Installation

1. Create & activate a virtual environment (optional but recommended):

   ```bash
   python -m venv venv
   source venv/bin/activate   # mac/linux
   venv\Scripts\activate     # windows
   ```
2. Install packages:

   ```bash
   pip install selenium beautifulsoup4 pandas lxml
   ```
3. Download chromedriver that exactly matches your Chrome version and place it on PATH or give its path to `Service(executable_path=...)` in the code.

---

## 5) How to run

1. Make sure Chrome + chromedriver are installed and compatible.
2. Edit script if needed (pages to scrape, CSV filename, headless flag).
3. Run:

   ```bash
   python amazon_toys_scraper.py
   ```

Note: If you want headless mode uncomment `chrome_options.add_argument('--headless')` but while developing, keep headless off to watch what happens.

---

## 6) Libraries used (and why)

* `selenium` — drives a real browser (Chrome) so that JavaScript-rendered content on pages (Amazon) is loaded and available. Essential because Amazon results are often JS-heavy or dynamically loaded.

  * `webdriver.Chrome`, `Service`, `Options`: used to start/manage the Chrome browser instance.
  * `By`, `WebDriverWait`, `expected_conditions`: used to wait reliably for specific DOM elements to become present before parsing.

* `bs4 (BeautifulSoup)` — parses the page source HTML returned by Selenium into a navigable tree so we can find product cards and extract text/attributes with `.find()` / `.select()`.

* `pandas` — used to convert the `products` list of dicts into a DataFrame and save to CSV. Pandas makes saving and later analyzing the scraped table much easier.

* `time` — simple sleeps (`time.sleep`) to give the page extra time for dynamic content or throttling.

* `re` — regular expressions used as a fallback to extract price-like patterns from block text when price tags are missing.

---

## 7) Code walkthrough (key parts explained)

Below is a concise walkthrough of the important blocks in your script.

### `start_driver()`

* Builds Chrome `Options` (user-agent, no sandbox, disable gpu).
* Optionally supports headless mode (commented out).
* Creates `Service()` and returns `webdriver.Chrome(service=service, options=chrome_options)`.

**Note:** In some environments you should pass the chromedriver path: `Service(executable_path='path/to/chromedriver')`.

### `for page in range(1, 5):` loop

* For each page number constructs the search URL and calls `driver.get(url)`.
* Uses `WebDriverWait` to wait up to 10 seconds for `div.s-main-slot` — the container Amazon uses for search results — to appear. This reduces errors if page is slow.
* `time.sleep(3)` then gives an extra buffer.

### Parsing with BeautifulSoup

* `soup.find_all('div', {'data-component-type': 's-search-result'})` returns one product entry per result card.
* For each `item` the script attempts to extract:

  * `Title`: `h2` tag text.
  * `Product URL`: anchor with class `a-link-normal s-no-outline` (prefix with `https://www.amazon.com`).
  * `Price`: several fallbacks using CSS selectors: `span.a-price > span.a-offscreen`, `span.a-price-whole`, `span.a-color-base`. Also a final regex fallback to find `$...` patterns in full text.
  * `Rating`: `span.a-icon-alt` text (usually "4.6 out of 5 stars").
  * `Rating Count`: `span` with classes `a-size-base s-underline-text`.
  * `Past Month Bought`: looks for `span.a-size-base a-color-secondary` and checks if its text includes "bought in past month".
* Collates each product into a dict and appends to `products` list.

### Periodic saves & driver resets

* Every 10 pages the code saves a partial CSV (`amazon_toys_scraped_partial.csv`) to avoid losing data during a long run.
* Every 50 pages it quits and restarts the driver to reduce memory leaks / Chrome crashes.

### Finalization

* After the loop it quits the driver and creates `df1 = pd.DataFrame(products)`. The code prints completion but does not actually call `df1.to_csv(...)` — see suggestions below to fix that.

---

## 8) Output columns explained (mapping to screenshot)

* `Title` — the product title text (column B in your screenshot).
* `Price` — price string like `$24.99` or fallback strings like `See Price in Cart`.
* `Rating` — textual rating like `4.6 out of 5 stars`.
* `Rating Count` — number of ratings (e.g., `3,086`) or `N/A`.
* `Past Month Bought` — short text like `6K+ bought in past month` if Amazon shows it.
* `Product URL` — full product link (starts with `https://www.amazon.com`).
* `Page Number` — which search results page the product was scraped from.

These map to the screenshot columns `Title`, `Price`, `Rating`, `Rating Count`, `Past Month`, `Product URL`, `Page Number`, and `Category name` (your code does not extract category name; that column in the screenshot may be from a later join or manual add).

---

## 9) Notes, best practices & troubleshooting

* **Chromedriver version mismatch**: If the driver fails to start, ensure the chromedriver binary version matches your installed Chrome version.
* **Headless issues**: Some sites behave differently in headless mode; debug in visible mode first.
* **IP blocking / rate limits**: Amazon aggressively blocks scraping. Add randomized `time.sleep()` delays, rotate IPs, or use proxies if you need to scale (and ensure legal/terms compliance).
* **Selectors break**: Amazon frequently changes HTML; treat selectors as brittle and be prepared to update them.
* **Missing final CSV save**: The script currently prints that it saved data but the final `to_csv` is commented out. Replace or uncomment to save final data:

  ```python
  df1.to_csv("amazon_toys_scraped.csv", index=False)
  ```
* **Stability**: Increase `WebDriverWait` timeout or add more explicit waits if some elements are not present.

---

## 10) Ideas for improvements

* Save final CSV at end (`df1.to_csv(...)`).
* Add CLI arguments for page range, output filename, headless mode.
* Improve price parsing using more robust selectors and normalization (convert `$1,234.56` to float `1234.56`).
* Extract `ASIN` (Amazon Standard Identification Number) from product URL to enable deduplication.
* Add logging (Python `logging`) instead of `print()`.
* Add try/except around the entire `for item in results` block to isolate problematic cards.
* Use a retry/backoff when Amazon returns empty results or temporary block pages.
* Store increments into a database (SQLite) for robustness.

---

## 11) Legal & ethical reminder

Scraping Amazon may violate their Terms of Service. Also heavy automated scraping can result in IP bans. Consider Amazon’s Product Advertising API or other official methods for large-scale, sustainable data collection. Always respect robots.txt, site terms, and local laws.

---

## Final quick checklist before running

* [ ] Chrome installed and chromedriver on PATH or `Service(executable_path=...)` updated.
* [ ] Installed Python dependencies via pip.
* [ ] Decide whether to enable headless mode.
* [ ] Consider short randomized sleeps between requests to reduce rate.

---

If you want, I can:

* produce a polished `amazon_toys_scraper.py` with the final CSV save and CLI args,
* add price normalization code and ASIN extraction,
* produce a smaller helper script to convert the CSV into a cleaned table.

Which of those would you like next?

---

## 12) Images to include (recommended)

To help visualize how the script works and what the output looks like, add the following images into your project folder (create an `images/` folder) and reference them in this README using the file names below.

1. **Search results page screenshot**

   * **Filename:** `images/amazon_search_results_page.png`
   * **What to capture:** A full-page screenshot of an Amazon search results page (the same URL your script opens). Highlight the `div.s-main-slot` area with a red box in an image editor so it's clear where the script reads results.
   * **Markdown:** `![Amazon search results page](images/amazon_search_results_page.png)`

2. **Single product card zoom**

   * **Filename:** `images/product_card_zoom.png`
   * **What to capture:** Crop a single product card (one `.s-search-result`) showing the title, price, rating, and "bought in past month" text. Add small numbered callouts (1=Title, 2=Price, 3=Rating, 4=Rating Count, 5=Past Month Bought) so users see which fields map to which selectors.
   * **Markdown:** `![Product card zoom](images/product_card_zoom.png)`

3. **HTML selectors overlay**

   * **Filename:** `images/selectors_overlay.png`
   * **What to capture:** Same product card but overlay the CSS selectors used in the code next to the elements (e.g., `span.a-price > span.a-offscreen`, `h2`, `a.a-link-normal.s-no-outline`, `span.a-icon-alt`). This helps future-proof debugging when selectors break.
   * **Markdown:** `![Selectors overlay](images/selectors_overlay.png)`

4. **Sample output CSV / spreadsheet**

   * **Filename:** `images/sample_output_table.png`
   * **What to capture:** A screenshot of the output CSV opened in Excel or a table view showing the columns: `Title`, `Price`, `Rating`, `Rating Count`, `Past Month Bought`, `Product URL`, `Page Number` (matching your earlier screenshot). Optionally highlight a few rows and map them back to the product card.
   * **Markdown:** `![Sample output table](images/sample_output_table.png)`

5. **Flow diagram (optional but useful)**

   * **Filename:** `images/flow_diagram.png`
   * **What to capture:** A simple flowchart showing steps: `Start -> Open URL (Selenium) -> Wait for s-main-slot -> Parse with BeautifulSoup -> Extract fields -> Append to list -> Periodic save -> Final CSV`.
   * **Markdown:** `![Flow diagram](images/flow_diagram.png)`

---

### How to add images to the README

1. Create an `images/` folder next to your README and script.
2. Save each image using the filenames above.
3. Edit this README and place the markdown image lines where you'd like the visual to appear (e.g., right after the "Code walkthrough" section).

Example snippet to insert after the Code walkthrough section:

```markdown
### Visual guide

![Amazon search results page](images/amazon_search_results_page.png)

![Product card zoom](images/product_card_zoom.png)

![Selectors overlay](images/selectors_overlay.png)

![Sample output table](images/sample_output_table.png)

![Flow diagram](images/flow_diagram.png)
```

---

If you'd like, I can **generate** sample images for you (e.g., flow diagram and annotated product card mockups). Tell me which specific images you want me to create and I will produce them.
