# [Searching in Elastic Search](https://www.youtube.com/watch?v=CCTgroOcyfM)
[Beginner's Crash Course to Elastic Stack - Part 2: Relevance of a search
](https://youtu.be/CCTgroOcyfM?si=7WtjGl3oYCHguZzQ)
[Github](https://github.com/LisaHJung/Part-2-Understanding-the-relevance-of-your-search-with-Elasticsearch-and-Kibana-/blob/main/README.md)

[Aggregations](https://github.com/jendiamond/kibana/wiki/Search-1#aggregations) | [Combination of Query & Aggregation Requests](https://github.com/jendiamond/kibana/wiki/Search-1#combination-of-query--aggregation-requests)

## Precision = True Positives / True positives + False positives
All retrieved results are a perfect match to the query. 
Even if it means returning less documents

## Recall = True Positives / True positives + False negatives
Retrieve more results
Even if documents may not be a perfect match

---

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

+ The name of the aggregation is "by_category". 
+ The field you are looking for is "category"
+ The amount (size) you are looking for is up to 100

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

### Aggregation Report

The Syntax:
```
GET enter_name_of_the_index_here/_search
{
  "aggs": {
    "name your aggregation here": {
      "specify aggregation type here": {
        "field": "name the field you want to aggregate here",
        "size": state how many buckets you want returned here
      }
    }
  }
}
```

Like this:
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

### The result:
You will find the aggregations report under the hits (collapse the hits in the return by using the arrow)
![Screenshot 2024-11-04 at 3 41 13 PM](https://github.com/user-attachments/assets/3192aebb-30d5-43c7-85b5-e9b01b874f7f)

#### The aggregation report looks like this:  
"buckets" give you  
+ an array of all the categories that exist
+ The name of the category `"key" : "POLITICS"`
+ The amount of documents in that category `"doc_count" : 35602`

```
  "aggregations" : {
    "by_category" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : "POLITICS",
          "doc_count" : 35602
        },
        {
          "key" : "WELLNESS",
          "doc_count" : 17945
        },
        ... more
     ]
   }
}

```

---

## Combination of a Match Query & Aggregation Requests

Search for the most significant term in a category

**Syntax:**
```
GET apps-news-heading-jendiamond/_search 
{
  "query": {
    "match": {
      "Enter the name of the field": "Enter the value you are looking for"
    }
  },
  "aggregations": {
    "Name your aggregation here": {
      "significant_text": {
        "field": "Enter the name of the field you are searching for"
      }
    }
  }
}
```

**Example:**
```
GET apps-news-heading-jendiamond/_search  
{
  "query": {
    "match": {
      "category": "ENTERTAINMENT"
    }
  },
  "aggregations": {
    "popular_in_entertainment": {
      "significant_text": {
        "field": "headline"
      }
    }
  }
}
```

Response:
```
...
  "aggregations" : {
    "popular_in_entertainment" : {
      "doc_count" : 17362,
      "bg_count" : 209527,
      "buckets" : [
        {
          "key" : "trailer",
          "doc_count" : 410,
          "score" : 0.20821949710931825,
          "bg_count" : 504
        },
        {
          "key" : "movie",
          "doc_count" : 437,
          "score" : 0.1506452864034305,
          "bg_count" : 755
        },
        {
          "key" : "kardashian",
          "doc_count" : 349,
          "score" : 0.1281692946451422,
          "bg_count" : 571
        },
...
```


### Precision and Recall - Increasing Recall

Syntax:
```
GET the name of the index/_search  
{
  "query": {
    "match": {
      "Specify the field you want to search": {
        "query": "Enter search terms"
      }
    }
  }
}
```

**Example:**
```
GET apps-news-heading-jendiamond/_search  
{
  "query": {
    "match": {
      "headline": {
        "query": "Khloe Kardashian Kendall Jenner"
      }
    }
  }
}
```

#### Expected response from Elasticsearch:

By default, the match query uses an "OR" logic.  
If a document contains one of the search terms,  
Elasticsearch will consider that document as a hit.

"OR" logic results in higher number of hits, thereby increasing recall.  
However, the hits are loosely related to the query and lowering precision as a result.

```
more...
  "hits" : {
    "total" : {
      "value" : 955,
      "relation" : "eq"
    },
    "max_score" : 22.219196,
    "hits" : [
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "K4xe6ZIBxQShm_3PZweq",
        "_score" : 22.219196,
        "_source" : {
          "date" : "2017-12-04",
          "short_description" : "The two of course asked Kim Kardashian what she thought.",
          "@timestamp" : "2017-12-04T00:00:00.000-08:00",
          "link" : "https://www.huffingtonpost.com/entry/kendall-jenner-khloe-kardashian-decide-whether-to-buy-guns-on-keeping-up-with-the-kardashians_us_5a251d22e4b0a02abe922e5c",
          "category" : "ENTERTAINMENT",
          "headline" : "Kendall Jenner, Khloe Kardashian Decide Whether To Buy Guns On 'Keeping Up With The Kardashians'",
          "authors" : "Ron Dicker"
        }
      },
... more
```

## Increasing Precision

We can increase precision by adding an "and" operator to the query.
(This query makes it query TOO precise)

**Syntax:**
```
GET enter_name_of_index_here/_search
{
  "query": {
    "match": {
      "Specify the field you want to search": {
        "query": "Enter search terms",
        "operator": "and"
      }
    }
  }
}
```

**Example:**
```
GET apps-news-heading-jendiamond/_search  
{
  "query": {
    "match": {
      "headline": {
        "query": "Khloe Kardashian Kendall Jenner",
        "operator": "and"
      }
    }
  }
}
```

**Results:**
```
    "hits" : [
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "K4xe6ZIBxQShm_3PZweq",
        "_score" : 22.219196,
        "_source" : {
          "date" : "2017-12-04",
          "short_description" : "The two of course asked Kim Kardashian what she thought.",
          "@timestamp" : "2017-12-04T00:00:00.000-08:00",
          "link" : "https://www.huffingtonpost.com/entry/kendall-jenner-khloe-kardashian-decide-whether-to-buy-guns-on-keeping-up-with-the-kardashians_us_5a251d22e4b0a02abe922e5c",
          "category" : "ENTERTAINMENT",
          "headline" : "Kendall Jenner, Khloe Kardashian Decide Whether To Buy Guns On 'Keeping Up With The Kardashians'",
          "authors" : "Ron Dicker"
        }
      }
    ]
  }
```

---

### minimum_should_match
This parameter allows you to specify the minimum number of terms a document should have to be included in the search results.

This parameter gives you more control over fine tuning precision and recall of your search.

**Syntax:**
```
GET enter_name_of_index_here/_search
{
  "query": {
    "match": {
      "headline": {
        "query": "Enter search term here",
        "minimum_should_match": Enter a number here
      }
    }
  }
}
```

**Example:**
```
GET apps-news-heading-jendiamond/_search  
{
  "query": {
    "match": {
      "headline": {
        "query": "Khloe Kardashian Kendall Jenner",
        "minimum_should_match": 3
      }
    }
  }
}
```

**Result:**
```
    "total" : {
      "value" : 6,
      "relation" : "eq"
    },
    "max_score" : 22.219196,
    "hits" : [
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "K4xe6ZIBxQShm_3PZweq",
        "_score" : 22.219196,
        "_source" : {
          "date" : "2017-12-04",
          "short_description" : "The two of course asked Kim Kardashian what she thought.",
          "@timestamp" : "2017-12-04T00:00:00.000-08:00",
          "link" : "https://www.huffingtonpost.com/entry/kendall-jenner-khloe-kardashian-decide-whether-to-buy-guns-on-keeping-up-with-the-kardashians_us_5a251d22e4b0a02abe922e5c",
          "category" : "ENTERTAINMENT",
          "headline" : "Kendall Jenner, Khloe Kardashian Decide Whether To Buy Guns On 'Keeping Up With The Kardashians'",
          "authors" : "Ron Dicker"
        }
      },
```

