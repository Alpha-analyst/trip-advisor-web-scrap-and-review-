# TripAdvisor Hotel Review Scraper

> This project is **Episode 3: The endless review page** of [Alpha Analyst](https://alpha-analyst.github.io/#ep-tripadvisor-scraper), my portfolio told as a manga.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-scraping-4B8BBE)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)

**▶ Try it now, no install:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Alpha-analyst/trip-advisor-web-scrap-and-review-/blob/main/tripadvisor_scraper.ipynb)

A Python scraper that collects guest reviews from TripAdvisor hotel pages and saves them as a clean dataset for **sentiment analysis, customer-experience research and hospitality benchmarking**.

## What it collects

For every review: **hotel name, location, review title, full review text, reviewer, review date and star rating.**

The scraper:
- follows TripAdvisor's pagination to collect up to 50 reviews per hotel
- runs across a list of hotel URLs in one go
- pauses between requests and sends browser-like headers
- exports everything to `hotel_reviews.xlsx`

## Run it

```bash
git clone https://github.com/Alpha-analyst/trip-advisor-web-scrap-and-review-.git
cd trip-advisor-web-scrap-and-review-
pip install -r requirements.txt
python tripadvisor_scraper.py
```

Edit the `urls` list in `tripadvisor_scraper.py` to choose which hotels to scrape. The notebook version (`tripadvisor_scraper.ipynb`) runs in Google Colab and downloads the Excel file automatically.

## Notes

- TripAdvisor changes its page layout often, so the CSS class selectors may need updating.
- Scrape responsibly: keep the request rate low and respect the site's terms of use.

## Next steps

- [ ] Sentiment scoring (VADER or a transformer model) on the collected reviews
- [ ] Topic modelling to surface recurring complaints and praise
- [ ] A dashboard comparing hotels by rating and sentiment

## Author

<a href="https://github.com/Alpha-analyst"><img src="https://raw.githubusercontent.com/Alpha-analyst/Alpha-analyst/main/assets/avatar.png" width="60" align="left" style="margin-right:12px;border-radius:50%" alt="Subhadip Pal"></a>

**Subhadip Pal**, MBA (Business Analytics & Finance) · [GitHub](https://github.com/Alpha-analyst)
