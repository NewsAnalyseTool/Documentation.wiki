This is the documentation of the Tagesschau crawler. You can find the corresponding repository [here](https://github.com/SearchTrendAnalyseTool/ScalaTageschauCrawler).

# Overview

This program retrieves all news available from the Taggeschau news API for world and and writes
their content into a MongoDB. It gathers a list of links from these feeds:
[World RSS Feed](https://feeds.bbci.co.uk/news/world/rss.xml) and [Top RSS Feed](https://feeds.bbci.co.uk/news/rss.xml), then uses this list to scrape every 
item using jsoup and HTML tags corresponding to the desired data. After this process, the program scrapes each link to obtain the content needed to fill out 
the Dataobject described in the overview page.

<img width="1209" alt="BBC_Crawler_Image" src="https://private-user-images.githubusercontent.com/83031014/307108660-161fc28e-b72d-4000-a632-d709d5e9e3f5.PNG?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDg2MjcxNDgsIm5iZiI6MTcwODYyNjg0OCwicGF0aCI6Ii84MzAzMTAxNC8zMDcxMDg2NjAtMTYxZmMyOGUtYjcyZC00MDAwLWE2MzItZDcwOWQ1ZTllM2Y1LlBORz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAyMjIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMjIyVDE4MzQwOFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWIzMjQxMjQyZmFlNGVkYTZkMzM1OGQyNjA1OGNhN2E4YzkyYjIzODczMDEyOGNlOWE1OTkzOTA2MmFlY2UyNTUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.z0TyUCXa6AilyTtJjumudEhNSsiE7qCoh-900u0d6dY">

# Installation and Setup

Clone [this](https://github.com/NewsAnalyseTool/BBCScalaCrawler) repository.
To run the project, you need:
- JVM **11**
- sbt 1.9.6

# Getting Started

1. An operating MongoDB.
2. In the Main file, set the value of `connectionString` to the connection string of your MongoDB.
3. Open the terminal in the root folder of the BBC-Crawler.
4. Use `sbt run` to start the program.

# Scraping

If the BBC changes its News Structure, you may need to update the HTML selectors in the select statements of the `scrapeNewsPageInfo` function. You can find this function in the main file.

The following HTML tags are scraped:
- title: "hi"
- text: "article" 
- category: "meta[property=article:section]"
- time: "time[datetime]").attr("datetime")"

# Recommendations 

To retrieve all news, please run the program at relatively frequent intervals, as the feeds only show the 80 latest additions on the NewsPages. Every 15 minutes seems to be sufficient.
