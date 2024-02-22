This is the documentation of the BBC crawler. You can find the corresponding repository currently [here](https://github.com/NewsAnalyseTool/BBCScalaCrawler).

# Overview

This program retrieves all news available on the BBC RSS feeds for world and top categories and writes
 their content into a MongoDB. It gathers a list of links from these feeds:
  [World RSS Feed](https://feeds.bbci.co.uk/news/world/rss.xml) and [Top RSS Feed](https://feeds.bbci.co.uk/news/rss.xml), then uses this list to scrape every 
  item using jsoup and HTML tags corresponding to the desired data. After this process, the program scrapes each link to obtain the content needed to fill out 
  z65t+üpo
   the Dataobject described in the overview page.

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
