# Full Text Queries | Combined Queries | Fine Tune the Relevance of Search Results
[Youtube](https://www.youtube.com/watch?v=2KgJ6TQPIIA&list=PL_mJOmq4zsHZYAyK606y7wjQtC0aoE6Es&index=3)[Github](https://github.com/LisaHJung/Part-3-Running-full-text-queries-and-combined-queries-with-Elasticsearch-and-Kibana)
## Match Query
When the order or the proximity of the search terms are not as important in finding relevant docume nts

**Syntax:**
```
GET apps-news-heading-jendiamond/_search 
{
  "query": {
    "match": {
      "Enter the name of the field you want to search": {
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
        "query": "Shape of you"
      }
    }
  }
}
```

## Match Phrase Query

**Syntax:**
```
GET apps-news-heading-jendiamond/_search 
{
  "query": {
    "match_phrase": {
      "Specify the field you want to search over": "Enter the phrase you are searching for"
    }
  }
}
```

**Example:**
```
GET apps-news-heading-jendiamond/_search  
{
  "query": {
    "match_phrase": {
      "headline": {
        "query": "Shape of You"
      }
    }
  }
}
```

```

GET apps-news-heading-jendiamond/_search
{
    "query": {
        "match_all": {
          "headline": {
            "query": "Shape of You"
          }
      }
    }
}
```

