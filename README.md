# Amazon Price Tracker (Python)

A simple and reliable Amazon price tracking script built with Python.  
The script periodically checks a product’s price, stores price history in a CSV file, and sends a Gmail notification when the price changes.

## Features

- Scrapes Amazon product title and price
- Stores price history in a CSV file
- Detects price changes (avoids duplicate entries)
- Sends Gmail alerts on price updates
- Uses environment variables for secure email credentials
- Clean, modular, and readable code structure

## Technologies Used

- Python 3
- requests
- BeautifulSoup (bs4)
- smtplib
- CSV
- logging

## Project Structure

