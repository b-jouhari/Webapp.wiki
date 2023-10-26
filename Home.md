# Web Scraping App

## Overview
 
This web scraping app is a small, user-friendly website that allows the user to type a URL into an input box and then do the following: 

1. List all images from the target URL and show them to the user in a gallery control. 
2. Count all the words (display the total) and display the top 10 occurring words and their count in chart. 

## Non-Functional Aspects

The following non-functional aspects were considered in the development of this app: 

**Security**: The app uses HTTPS to secure all communication between the user and the server. Additionally, the app validates all input from the user to prevent malicious attacks. 

**Performance**: The app uses asynchronous web scraping to improve performance. This allows the user to continue interacting with the app while the web scraping operations are running. 

**Maintainability**: The app is well-organized and modular, making it easy to maintain and extend. 

**Reusability**: The app uses the IWebScrapedHtmlHelper interface and the WebScrapedHtmlHelper class to provide a reusable abstraction for the web scraping logic. 

## Areas of Uniqueness/Importance 

One area of uniqueness of this app is the use of a  gallery control to display the images from the target URL. This makes it easy for the user to browse through the images and view them in a larger format. 

Another area of uniqueness is the use of a chart to display the top 10 occurring words and their count. This allows the user to quickly and easily identify the most important keywords on the target web page. 

## Justifications for Choices 

The following choices were made in the development of this app: 

**Gallery control**: A gallery control was chosen to display the images from the target URL because it is a user-friendly and visually appealing way to present the images. 

**Chart**: A table or chart was chosen to display the top 10 occurring words and their count because it is a clear and concise way to present the data. 

**Asynchronous web scraping**: Asynchronous web scraping was chosen to improve the performance of the app. It allows the user to continue interacting with the app while the web scraping operations are running. 

**TDD**: The code is well-tested, with unit tests covering most of the major functionality.

## How to Use the App 

To use the app, simply type a URL into the input box and click Start Scaping button. The app will then scrape the target web page for images and text. Once the scraping is complete, the app will display the images in a gallery control and the top 10 occurring words and their count in a  chart. 

## Conclusion 

This web scraping app is a small, user-friendly website that allows the user to easily scrape web pages for images and text. The app is secure, performant, maintainable, and reusable. Additionally, the app uses a carousel or gallery control to display the images from the target URL and a table or chart to display the top 10 occurring words and their count. 

 