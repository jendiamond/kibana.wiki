## Retrieve all documents from an index

### GET apps-news-heading-jendiamond/_search

```
{
  "took" : 4,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 10000,
      "relation" : "gte"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "-Ite6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-04",
          "short_description" : "The “Bohemian Rhapsody” star also said his experience working with the director during the Oscar-nominated film “was not pleasant.”",
          "@timestamp" : "2019-02-04T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/rami-malek-says-bryan-singers-accusers-deserve-to-have-their-voice-heard_n_5c5872fae4b0871047564cc0",
          "category" : "ENTERTAINMENT",
          "headline" : "Rami Malek Says Bryan Singer’s Accusers Deserve ‘To Have Their Voice Heard’",
          "authors" : "Elyse Wanshel"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "-Yte6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-04",
          "short_description" : "The Democratic leaders couldn't stay long for one very important reason.",
          "@timestamp" : "2019-02-04T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/chuck-schumer-nancy-pelosi-stephen-colbert-super-bowl_n_5c5809f0e4b09293b205b445",
          "category" : "COMEDY",
          "headline" : "Chuck Schumer And Nancy Pelosi Crash Stephen Colbert's Super Bowl Party",
          "authors" : "Ron Dicker"
        }
      },
      ... more
      }
    ]
  }
}

```

GET apps-news-heading-jendiamond/_search

###  How many documents/hits?
What are the **Total number of hits**? 10, 000?  
The most there can be is 10,000  
`"relation" : "gte"` gte means _greater than or equal to_ 10,000 hits

```
  "hits" : {
    "total" : {
      "value" : 10000,
      "relation" : "gte"
    },
    "max_score" : 1.0,
```

### To get the exact total number of documents/hits. 
if relation is eq that means the exact nuber of hits.
```
GET apps-news-heading-jendiamond/_search  
{ "track_total_hits": true }
```

This returns:
```
  "hits" : {
    "total" : {
      "value" : 209527,
      "relation" : "eq"
    },
```

---

### Date Range query

```
GET apps-news-heading-jendiamond/_search  
{
  "query": {
    "range": {
      "date": {
        "gte": "2015-06-20",
        "lte": "2015-09-22"
      }
    }
  }
}
```

This returns:
```
  "hits" : {
    "total" : {
      "value" : 8388,
      "relation" : "eq"
    },
```

## Two ways to search in Elastic Search Queries & Aggregation
### Queries
Retrieves documents that meet a criteria

### Aggregations
Summarizes data as metrics, statistics and other analytics 

```
GET apps-news-heading-jendiamond/_search  
{
  "aggs": {
    "by_category": {
      "terms": {
        "field": "category",
        "size": 100
      }
    }
  }
}
```

