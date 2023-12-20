This is the documentation of the web interface. You can find the corresponding repository [here](https://github.com/SearchTrendAnalyseTool/WebInterface).

## Tech Stack
Frontend:
* React (Typescript)
* Vite

Backend:
* Scala Play
* sbt

## Request-Response Cycle
This is the definition of the API that the backend provides to the frontend. Both the endpoints and the expected responses have been defined so that both components can be developed independently. As the project evolves, this definition may be adapted to allow for additional functionality. All version of the API can be found in the sections below. Don't be surprised if the routes don't contain the version like `/api/v2/...`. The first version was not implemented by the real backend, only by the test backend. So the second version, which will be the final one, is in a sense the only one really used.

<details>
<summary><h3>API v2 (Latest)</h3></summary>
This is the second version of the API specification.

### Endpoints
Two endpoints must be provided by the backend:
### 1. General Data Endpoint
The first endpoint provides the general data of all news sources in a specific time period.

The frontend will send the request to `/api/data`. The start end end dates must be specified with parameters in the requested url and must follow the ISO-8601 date format (yyyy-mm-dd):
```url
http://127.0.0.1:5000/api/data?startDate=2023-01-01&endDate=2023-12-31
```
The start date as well as the end date are always included in the interval. To request data from a single day, both parameters must be equal.

### 1. Response JSON-Object
The JSON object returned by the backend must have a certain structure in order for the frontend to process it.
(This structure is indifferent with the one specified in V1)

The type expected by the frontend has been defined using Typescript:
```typescript
type Response = {
    totalArticles: number;          // number of articles from all sources
    totalCategories: number;        // number of categories from all sources

    sources: {                      // list of news sources
        name: string;               // name of the source (e.g. "New York Times")
        articleCount: number;       // number of articles from this source
        articlePerc: number;        // percentage of articles from this source out of all sources
        categoryCount: number;      // number of categories from this source
        posArticles: number;        // number of positive articles from this source
        posArticlesPerc: number;    // percentage of positive articles from this source
        neuArticles: number;        // number of neutral articles from this source
        neuArticlesPerc: number;    // percentage of neutral articles from this source
        negArticles: number;        // number of negative articles from this source
        negArticlesPerc: number;    // percentage of negative articles from this source
        categories: {               // list of labels for articles or groups to which articles belong (e.g. "Politics", "Economy"); perhaps more detailed or specific to the source (e.g. "World War II" (detailed), "r/news" (specific to Reddit))
            name: string;           // the name of the category (see examples above)
            count: number;          // how many articles or posts belong to this category in the time period specified by the request
            pos: number;            // number of the articles with positive sentiment
            posPerc: number;        // percentage of positive articles out of all articles from this source in this category
            neu: number;            // number of the articles with neutral sentiment
            neuPerc: number;        // percentage of neutral articles out of all articles from this source in this category
            neg: number;            // number of articles with negative sentiment
            negPerc: number;        // percentage of negative articles out of all articles from this source in this category
        }[];
    }[];
};
```


### 2. Trend Data Endpoint 
This endpoint should provide data to display the trends of data from a news source. This for example could be to display how many articles from a specific source were positive over a timespan of a year. We want to display all sentiments (positive, neutral, negative) and also the trends of different categories from the source. In addition, the absolute values as well as the relative ones should be displayed. This would make up for two parameters: dataType and valueType.

<div style="margin-left: auto; margin-right: auto; width: 30%">

| Parameter |           Values           | Description                                                                 |
|-----------|:--------------------------:|-----------------------------------------------------------------------------|
| startDate |        [yyyy-mm-dd]        | Like in the data endpoint. Specifying the earliest articles considered.     |
| endDate   | [yyyy-mm-dd]               | Like in the data endpoint. Specifying the last date of articles considered. |
| source    | [reddit, tagesschau, etc.] | Source the articles come from                                               |
| dataType  | [categories, sentiment]    | The type of data the backend should send back.                              |
| dataValue | [absolute, relative]       | Whether the values per datapoint should be percentages or absolute values.  |

</div>

The data type can be `categories` or `sentiments. The value type can have the values `absolute` or `negative`. The frontend will request the route `/api/trend`. Two possible routes might look like the following:
```url
http://127.0.0.1:5000/api/v2/trend?startDate=2023-01-01&endDate=2023-12-31&source=reddit&dataType=categories&dataValue=absolute
http://127.0.0.1:5000/api/v2/trend?startDate=2023-01-01&endDate=2023-12-31&source=reddit&dataType=sentiment&dataValue=relative
```


### 2. Response JSON-Object

```typescript
type Response = {
    name: string;               // name of the source (e.g. "New York Times")
    articleCount: number;       // number of articles from this source
    articlePerc: number;        // percentage of articles from this source out of all sources
    categoryCount: number;      // number of categories from this source
    posArticles: number;        // number of positive articles from this source
    posArticlesPerc: number;    // percentage of positive articles from this source
    neuArticles: number;        // number of neutral articles from this source
    neuArticlesPerc: number;    // percentage of neutral articles from this source
    negArticles: number;        // number of negative articles from this source
    negArticlesPerc: number;    // percentage of negative articles from this source
    categories: {               // list of labels for articles or groups to which articles belong (e.g. "Politics", "Economy"); perhaps more detailed or specific to the source (e.g. "World War II" (detailed), "r/news" (specific to Reddit))
            name: string;           // the name of the category (see examples above)
            count: number;          // how many articles or posts belong to this category in the time period specified by the request
            pos: number;            // number of the articles with positive sentiment
            posPerc: number;        // percentage of positive articles out of all articles from this source in this category
            neu: number;            // number of the articles with neutral sentiment
            neuPerc: number;        // percentage of neutral articles out of all articles from this source in this category
            neg: number;            // number of articles with negative sentiment
            negPerc: number;        // percentage of negative articles out of all articles from this source in this category
        }[];
    }[];
};
```

</details>

***

<details>
<summary><h3>API v1 (Deprecated)</h3></summary>
This is the first version of the API specification. It is now marked as deprecated because it uses the request body of GET requests to parse content on the server side, ignoring the [HTTP recommendations](https://www.rfc-editor.org/rfc/rfc2616#section-4.3).

### Endpoints
The backend needs to provide a single endpoint for the frontend. When the user wants to update the data, a request is sent to the backend with a start and end date in the request body. The dates are given as a string and must follow the ISO-8601 date format (yyyy-mm-dd).

A request for the news data from February to August (both included) would have the following body:
```json
{
    "start": "2023-02-01",
    "end": "2023-08-31"
}
```

### Response JSON-Object
The JSON object returned by the backend must have a certain structure in order for the frontend to process it.

The type expected by the frontend has been defined using Typescript:
```typescript
type Response = {
    totalArticles: number;          // number of articles from all sources
    totalCategories: number;        // number of categories from all sources

    sources: {                      // list of news sources
        name: string;               // name of the source (e.g. "New York Times")
        articleCount: number;       // number of articles from this source
        articlePerc: number;        // percentage of articles from this source out of all sources
        categoryCount: number;      // number of categories from this source
        posArticles: number;        // number of positive articles from this source
        posArticlesPerc: number;    // percentage of positive articles from this source
        negArticles: number;        // number of negative articles from this source
        negArticlesPerc: number;    // percentage of negative articles from this source
        categories: {               // list of labels for articles or groups to which articles belong (e.g. "Politics", "Economy"); perhaps more detailed or specific to the source (e.g. "World War II" (detailed), "r/news" (specific to Reddit))
            name: string;           // the name of the category (see examples above)
            count: number;          // how many articles or posts belong to this category in the time period specified by the request
            pos: number;            // number of the articles with positive sentiment
            posPerc: number;        // percentage of positive articles out of all articles from this source in this category
            neg: number;            // number of articles with negative sentiment
            negPerc: number;        // percentage of negative articles out of all articles from this source in this category
        }[];
    }[];
};
```

This is an example of a JSON object as it might be returned from the back end:
```json
{
    "totalArticles" : 171,
    "totalCategories" : 10,
    "sources": [
        {
            "name": "Reddit",
            "articleCount": 76,
            "articlePerc" : 44.44,
            "categoryCount": 2,
            "posArticles": 19,
            "posArticlesPerc": 25,
            "negArticles": 57,
            "negArticlesPerc": 75,
            "categories": [
                {
                    "name": "r/politics",
                    "count": 31,
                    "pos": 2,
                    "posPerc": 6.45,
                    "neg": 29,
                    "negPerc": 93.55

                },
                {
                    "name": "r/news",
                    "count": 45,
                    "pos": 17,
                    "posPerc": 37.78,
                    "neg": 28,
                    "negPerc": 62.22
                }
        ]},
        {
            "name": "New York Times",
            "articleCount": 72,
            "articlePerc" : 42.11,
            "categoryCount": 4,
            "posArticles": 28,
            "posArticlesPerc": 38.89,
            "negArticles": 44,
            "negArticlesPerc": 61.11,
            "categories": [
                {
                    "name": "Politics",
                    "count": 34,
                    "pos": 12,
                    "posPerc": 35.29,
                    "neg": 22,
                    "negPerc": 64.71
                },
                {
                    "name": "Economy",
                    "count": 18,
                    "pos": 5,
                    "posPerc": 27.78,
                    "neg": 13,
                    "negPerc": 72.22
                },
                {
                    "name": "Technology",
                    "count": 12,
                    "pos": 7,
                    "posPerc": 58.33,
                    "neg": 5,
                    "negPerc": 41.67
                },
                {
                    "name": "Sports",
                    "count": 8,
                    "pos": 4,
                    "posPerc": 50,
                    "neg": 4,
                    "negPerc": 50
                }
        ]},
        {
            "name": "Tagesschau",
            "articleCount": 23,
            "articlePerc" : 13.45,
            "categoryCount": 4,
            "posArticles": 6,
            "posArticlesPerc": 6,
            "negArticles": 17,
            "negArticlesPerc": 94,
            "categories": [
                {
                    "name": "Military", 
                    "count": 3,
                    "pos": 2,
                    "posPerc": 66.67,
                    "neg": 1,
                    "negPerc": 33.33
                },
                {
                    "name": "Corona", 
                    "count": 13,
                    "pos": 0,
                    "posPerc": 0,
                    "neg": 13,
                    "negPerc": 100
                },
                {
                    "name": "Elections", 
                    "count": 5,
                    "pos": 3,
                    "posPerc": 60,
                    "neg": 2,
                    "negPerc": 40
                },
                {
                    "name": "Football", 
                    "count":  2,
                    "pos":  1,
                    "posPerc": 50,
                    "neg": 1,
                    "negPerc": 50
                }
        ]}
    ]
}
```

As you can see, there is redundant data in the JSON object. For example, the total number of articles can be calculated from the number of articles per news source. In order to minimize the amount of computation in the front-end, the back-end calculates this data and provides it (partially redundantly) to the front-end, which can then simply read the data from the JSON object. Of course, the backend has the additional task of ensuring data consistency.
</details>