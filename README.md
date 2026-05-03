# PixelsSuite Playwright Automation Test

This project contains an automated test script for verifying the image preview functionality of [PixelsSuite](https://www.pixelssuite.com/) using Playwright.

## Test Scenario

- **Feature Tested:** Image Format Conversion (PNG Compressor)
- **Test Type:** Positive test case
- **Description:** Upload a valid PNG image file and verify that the preview is displayed correctly on the page.

## Prerequisites

Make sure you have the following installed on your computer:

- Python 3.x — [Download here](https://www.python.org/downloads/)
- pip (comes with Python)

## Installation

### 1. Clone or download this repository

Download the repository as a ZIP and extract it, or clone it:

```bash
git clone https://github.com/YOUR_USERNAME/pixelssuite-playwright-test.git
cd pixelssuite-playwright-test
```

### 2. Install Playwright

```bash
pip install playwright
```

### 3. Install Chromium browser

```bash
python -m playwright install chromium
```

## Running the Test

Make sure you are inside the project folder, then run:

```bash
python image_preview_test.py --png sample.png
```

## Expected Output

```
========== TEST RESULT ==========
PNG file        : /path/to/sample.png
Preview detected: True
Status          : PASS
Screenshot      : /path/to/results/preview_pass.png
CSV             : /path/to/execution_results.csv
```

## Output Files

| File | Description |
|------|-------------|
| `execution_results.csv` | Contains the test execution result including status and screenshot path |
| `results/preview_pass.png` | Screenshot taken during the test run |

## Project Structure

```
pixelssuite-playwright-test/
│
├── image_preview_test.py      # Main Playwright test script
├── sample.png                 # Sample PNG image used for testing
├── execution_results.csv      # Auto-generated test results (CSV)
├── README.md                  # Project documentation
└── results/
    └── preview_pass.png       # Screenshot from test execution
```

## Notes

- The test runs in **non-headless mode** by default (you will see the browser open)
- To run in headless mode (no browser window), add `--headless`:
  ```bash
  python image_preview_test.py --png sample.png --headless
  ```
