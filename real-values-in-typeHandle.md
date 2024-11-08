
```
GET apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z/_search
{
  "size": 0, 
  
  "aggs": {
    "Type Handle": {
      "terms": {
        "field": "typeHandle.keyword",
        "size": 100
      }
    }
  }
}
```

This returned:
```
{
  "took" : 2,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 587,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "Type Handle" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : "ftvaArticle",
          "doc_count" : 445
        },
        {
          "key" : "ftvaCollection",
          "doc_count" : 66
        },
        {
          "key" : "ftvaEvent",
          "doc_count" : 63
        },
        {
          "key" : "eventSeries",
          "doc_count" : 13
        }
      ]
    }
  }
}
```