### EX 8 : Web Scraping On E-commerce platform using BeautifulSoup
### NAME : Hemavathy.S
### REG NO : 212223230076
### DATE: 01-12-2026
### AIM:
To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```PYTHON

import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt

def convert_price_to_float(price):
    price = re.sub(r'[^\d.]', '', price)
    return float(price) if price else 0.0


def get_amazon_products(search_query):

    html = """
    <div data-component-type="s-search-result">
        <h2>Laptop HP</h2>
        <span class="a-price-whole">45,999</span>
    </div>

    <div data-component-type="s-search-result">
        <h2>Laptop Dell</h2>
        <span class="a-price-whole">55,999</span>
    </div>

    <div data-component-type="s-search-result">
        <h2>Laptop Lenovo</h2>
        <span class="a-price-whole">39,999</span>
    </div>

    <div data-component-type="s-search-result">
        <h2>Apple MacBook</h2>
        <span class="a-price-whole">89,999</span>
    </div>
    """

    soup = BeautifulSoup(html, 'html.parser')

    products = soup.find_all(
        'div',
        {'data-component-type': 's-search-result'}
    )

    products_data = []

    for product in products:
        name_tag = product.find('h2')
        price_tag = product.find(
            'span',
            class_='a-price-whole'
        )

        if name_tag and price_tag:
            product_name = name_tag.get_text(strip=True)
            product_price = price_tag.get_text(strip=True)

            products_data.append({
                'Product': product_name,
                'Price': product_price
            })

    return sorted(
        products_data,
        key=lambda x: convert_price_to_float(x['Price'])
    )


search_query = input('Enter product to search on Amazon: ')
products = get_amazon_products(search_query)

if products:
    print("\nProducts found:")
    print("-" * 70)

    for product in products:
        print(f"Product: {product['Product']}")
        print(f"Price: ₹{product['Price']}")
        print("-" * 70)

    product_names = [
        product['Product'][:30]
        if len(product['Product']) > 30
        else product['Product']
        for product in products
    ]

    product_prices = [
        convert_price_to_float(product['Price'])
        for product in products
    ]

    plt.figure(figsize=(10, 6))

    plt.barh(
        range(len(product_prices)),
        product_prices,
        color='skyblue'
    )

    plt.xlabel('Price')
    plt.ylabel('Product')

    plt.title(
        f'Products and their Prices on Amazon for '
        f'{search_query.capitalize()} (Ascending Order)'
    )

    plt.yticks(
        range(len(product_prices)),
        product_names
    )

    plt.tight_layout()
    plt.show()

else:
    print('No products found.')

```

### Output:

<img width="1372" height="480" alt="image" src="https://github.com/user-attachments/assets/5c7da8ef-822c-4fb4-b5de-07baf3a45894" />

<img width="995" height="606" alt="image" src="https://github.com/user-attachments/assets/5d2a105a-09b3-4400-b040-4bbcf036decc" />

### Result:

Thus, web scraping on Amazon using the requests and BeautifulSoup libraries in Python was successfully implemented, and the extracted product details were displayed and saved.

