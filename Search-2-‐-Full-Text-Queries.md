# Full Text Queries | Combined Queries | Fine Tune the Relevance of Search Results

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
        "query": "Khloe Kardashian Kendall Jenner"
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
    "match": {
      "headline": {
        "query": "Khloe Kardashian Kendall Jenner"
      }
    }
  }
}
```