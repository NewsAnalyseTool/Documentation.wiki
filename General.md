There are some agreements that aren't specific to a single component, so this page contains all project wide documentation and specifications.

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