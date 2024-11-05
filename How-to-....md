## Create an index

[Follow the steps to create an index](https://github.com/jendiamond/kibana/wiki#upload-files)
Upload a json file from the Home page

---

## Delete an index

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
---

## Create an alias



---

## Swap indices in an alias



---

## Fetch a single document



---

## Fetch a single alias 



---

## Search documents using queries



---

## Sort documents



---

## Aggregate documents



---

## Boost certain fields when searching documents



---

## Change the index schema when creating the index



---

## Perform fuzzy searches



---

## Filter searchers with dates or any range or term queries



---
