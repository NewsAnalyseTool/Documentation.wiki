This is the documentation of the Tagesschau crawler. You can find the corresponding repository [here](https://github.com/SearchTrendAnalyseTool/ScalaTageschauCrawler).

# Overview

This program retrieves all available news from the Taggeschau news API and writes
their content into a MongoDB. It gathers a list of news items from [Tagesschau-News-API ](https://tagesschau.de/api2/news/), then interates trough the list to crawl every item using jsoup and HTML tags corresponding to the desired data and saving it in a JSON object to obtain the content needed to fill out the Dataobject described in the overview page.

![Tagesschau_Crawler_Img](https://i.imgur.com/ZtCrkgm.png)

# Installation and Setup

Clone [this](https://github.com/NewsAnalyseTool/ScalaTaggeschauCrawler) repository.
To run the project, you need:
- JVM **11**
- sbt 1.9.6

# Getting Started

1. An operating MongoDB.
2. In the Main file, set the value of `connectionString` to the connection string of your MongoDB.
3. Open the terminal in the root folder of the Tagesschau-Crawler.
4. Use `sbt run` to start the program.

# Crawling

If the Taggeschau API changes its News Structure, you may need to update the HTML selectors in the select statements of the `getTagesschauNewsPageApi` function. You can find this function in the crawler file.

