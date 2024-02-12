This page contains some general information about the project which is surely good to now if you want to have a deeper look at it. Also there are some agreements that aren't specific to a single component, so you will also find project wide agreements and specifications.

## Background Information
_(You may want to skip this part if you are more interested in the implementation rather than how we came up with the idea for this project.)_

This project was developed as part of a module at the Berlin University of Applied Sciences (HTW Berlin). The task in the module was to implement a larger project in which the [Google Trends API](https://trends.google.com/trends/) is used to analyze and display the development of search queries. There were no specific requirements; rather, part of the task was to develop our own ideas as a team on how the data could be processed and later visualized.

Although this sounds straight-forward, there were some difficulties with the API. Requests could only be sent every minute, which resulted in an insufficient amount of data that could be processed.

After a bit of back and forth, we decided to analyze the articles from various news sources and, if possible, establish a connection between them. This approach was not too far removed from the original idea of the module and was therefore a satisfactory solution.

## Project Architecture
Once the goal for the project was clear, we thought about an architecture and its various components that we would need to implement:

* Crawlers that retrieve the articles and posts from various news sources
* An analysis component that analyzes the data
* Multiple MongoDB collections for the raw and analyzed data
* A web interface that visualizes the data for a user


For a better understanding, this is what the architecture looks like:
<img width="4556" alt="Untitled(1)" src="https://github.com/NewsAnalyseTool/Documentation/assets/50482788/9cf44707-2ee3-47b2-9f1b-7dfdcf5e6d11">




---

## Programming Languages

## Database
All data is stored in a MongoDB with different collections. Each crawler and the analysis component has its own collection.

## Crawled Data
To avoid dealing with differently structured datasets, the crawlers clean up the data and store it in a specific structure:

* source
* title
* text
* category
* date

In addition, the reddit crawler also stores the...
* ...number of comments
* ...number of upvotes

## Testing
As most components are not easy to test and deal with constantly changing data, it would be too time consuming to set up normal unit and integration testing. To still be able to detect errors and find out why and where in the code they occurred, we decided to use detailed log files to always have a history of events to track and understand any problems. 