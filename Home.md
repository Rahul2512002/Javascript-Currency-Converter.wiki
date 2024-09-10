# Overview
The Currency Converter is a web-based application that allows users to convert between different currencies in real-time. By fetching live exchange rates from a third-party API, the app ensures accurate and up-to-date conversions for a wide range of global currencies. It is designed to be user-friendly, responsive, and efficient, making it a valuable tool for travelers, business professionals, or individuals dealing with international transactions.
# able of Contents
1. [Features](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#features)
2. [Installation](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#installation)
3. [Usage Guide](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#usage-guide)
4. [API Integration](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#api-integration)
5. [Error Handling](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#error-handling)
6. [Future Enhancements](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#future-enhancements)
7. [Contributing](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#contributing)
8. [License](https://github.com/Rahul2512002/Javascript-Currency-Converter/wiki/_new#license)
# Features
* Real-Time Currency Conversion: Fetches the latest exchange rates using a currency conversion API.
* Multi-Currency Support: Convert between multiple currencies with ease.
* Responsive Design: Works across all devices, including desktops and mobile phones.
* Simple and Intuitive Interface: User-friendly design with dropdowns for selecting currencies and an input field for the amount to be converted.
* Fast and Efficient: Instantaneous conversion and results display upon user input.
# Installation
## Prerequisites:
* A web browser (e.g., Chrome, Firefox).
* API Key from a currency exchange API provider (e.g., [OpenExchangeRates](https://openexchangerates.org/) or [ExchangeRate-API](https://www.exchangerate-api.com/)).
## Steps:
1. Clone the repository:

git clone https://github.com/Rahul2512002/Javascript-Currency-Converter.git

2. Navigate to the project directory:

cd currency-converter

3. Configure the API key: Open the script.js file and replace the placeholder YOUR_API_KEY with your API key:

const apiKey = 'YOUR_API_KEY';

4. Run the app: Open the index.html file in your web browser.
# Usage Guide
## Step-by-Step Instructions:
1. Select Currencies: Choose a base currency (currency you want to convert from) and a target currency (currency you want to convert to) using the dropdown menus.
2. Enter Amount: Input the amount of money you want to convert in the input field.
3. Convert: Click the "Convert" button. The app will fetch the current exchange rate from the API and display the converted value in the target currency.
## Example:
If you enter 100 and choose USD as the base currency and EUR as the target currency, the app will show the equivalent amount in euros based on the real-time exchange rate.
# API Integration
The Currency Converter fetches real-time exchange rates from a third-party API like [OpenExchangeRates](https://openexchangerates.org/) or [ExchangeRate-API](https://www.exchangerate-api.com/). To make API calls, follow these steps:
1. Obtain an API key by registering at the chosen API provider's website.
2. Use the fetch method in JavaScript to retrieve exchange rate data and update the user interface accordingly.

fetch(`https://api.exchangerate-api.com/v4/latest/USD?api_key=${apiKey}`)

  .then(response => response.json())

  .then(data => {

    const rate = data.rates[targetCurrency];

    const convertedAmount = amount * rate;

    displayResult(convertedAmount);

  })

  .catch(error => console.error('Error fetching exchange rates:', error));
# Error Handling
The application handles various errors to ensure a smooth user experience:

* Invalid Input: If the user enters a non-numeric value or leaves the amount field empty, the app prompts the user to input a valid amount.
* API Errors: If the API request fails (e.g., due to network issues or invalid API key), an error message is displayed informing the user.
* Empty Selection: If no currency is selected in the dropdown menus, the app reminds the user to choose both the base and target currencies.
# Future Enhancements
* Historical Data: Display currency trends and historical exchange rates over selected time frames.
* Favorites: Allow users to save and access their favorite currency pairs for quicker conversions.
* Graphical Data Representation: Add visual charts to track currency trends.
* Offline Mode: Cache the most recent exchange rates for offline conversions.
# Contributing
We welcome contributions to the Currency Converter project! If you have any feature requests, bug reports, or code improvements, please follow these steps:
1. Fork the repository.
2. Create a new branch with a descriptive name (feature-new-functionality).
3. Commit your changes and push them to your fork.
4. Open a pull request and describe your changes.
# License
This project is licensed under the MIT License. See the LICENSE file for more details.


