# Cryptocurrency Data Extraction and Analysis
This project is a Python-based solution for extracting real-time cryptocurrency data from the CoinMarketCap API. It automates the process of fetching data, storing it, and performing basic analysis and visualization to identify trends.

## Features
- Automated API Extraction: Connects to the CoinMarketCap API to pull the latest data for the top 15 cryptocurrencies.

- Data Transformation: Uses the Pandas library to normalize the JSON data from the API into a clean, structured DataFrame for easy manipulation.

- Data Appending: Includes a function to automatically fetch new data and append it to an existing DataFrame or CSV file, allowing for continuous data collection.

- Time-Series Analysis: Visualizes cryptocurrency price trends over time.

- Data Visualization: Uses Seaborn and Matplotlib to create a line plot showing price changes over time for specific cryptocurrencies and a point plot to compare percentage changes across different timeframes (1h, 24h, 7d, etc.).

## Requirements
To run this notebook, you will need the following Python libraries installed:

- requests

- json

- pandas

- seaborn

- matplotlib

## Setup and Usage
- Obtain a CoinMarketCap API Key: You will need a CoinMarketCap API key to access the data. You can get one from the CoinMarketCap API website.

- Clone the Repository: Clone this repository to your local machine.

- Update the API Key: Open the Automate API Extraction + Appending Data + Extra -- Project.ipynb file and replace the placeholder API key '0ad53085-1cb2-4eb8-ad9e-3ffbd7e56509' with your own key.

- Run the Notebook: Execute the cells in the Jupyter Notebook to run the script. The code will start fetching data, performing analysis, and generating plots.

## Data Visualization
After Data extraction, I visualized the data on the basis of :

### Values VS percent change

<img width="465" height="351" alt="Screenshot 2025-09-13 at 6 48 25 PM" src="https://github.com/user-attachments/assets/20240575-53dd-4509-ba31-35e2d9cd22b4" />

### USD Price vs Timestamp

<img width="487" height="260" alt="Screenshot 2025-09-13 at 6 48 56 PM" src="https://github.com/user-attachments/assets/c7118c81-17a4-4616-a561-9876325be239" />


