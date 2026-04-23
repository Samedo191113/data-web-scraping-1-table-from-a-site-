# data-web-scraping-1-table-from-a-site-
A Python web scraper that extracts GDP data for 217 countries from Worldometers and exports it to a structured CSV file.

## Overview
This project scrapes live GDP data from Worldometers (worldometers.info/gdp/gdp-by-country/) 
using Python's `requests` and `BeautifulSoup` libraries, structures it into a Pandas DataFrame, 
and exports the result as a CSV file.

## Features
- Scrapes GDP data for 217 countries
- Extracts four key columns: Country, GDP, GDP Growth, and GDP per Capita
- Cleans and structures raw HTML table data using BeautifulSoup
- Exports the final dataset to a CSV file using Pandas

## Tech Stack
- Python 3
- requests
- BeautifulSoup (bs4)
- pandas

## Output
A CSV file containing country-level GDP statistics including total GDP (USD), 
annual GDP growth rate (%), and GDP per capita (USD).


