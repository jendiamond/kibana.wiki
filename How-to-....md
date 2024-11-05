## 1. Create an index

[Follow the steps to create an index](https://github.com/jendiamond/kibana/wiki#upload-files)
Upload a json file from the Home page

---

## 2. [Delete an index](https://youtu.be/CCTgroOcyfM?si=RscW-TR2I7TStxu0&t=2587)

**`DELETE new_headlines`**

**Returns**  `{ "acknowledged": true }`

#### Check that it is deleted
`GET new_headlines` 

**Returns:**  
```
{
  "error" : {
    "root_cause" : [
      "type" : "index_not_found_exception",
      "reason" : "no such index [news_headlines]",
      ...
}
```

---

## 3. Create an alias



---

## 4. Swap indices in an alias



---

## 5. Fetch a single document



---

## 6. Fetch a single alias 



---

## 7. Search documents using queries



---

## 8. Sort documents



---

## 9. Aggregate documents



---

## 10. Boost certain fields when searching documents



---

## 11. Change the index schema when creating the index



---

## 12. Perform fuzzy searches



---

## 13. Filter searchers with dates or any range or term queries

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

---
