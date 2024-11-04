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
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "-ote6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-03",
          "short_description" : "A blunt comment from a salesperson made a lasting impression.",
          "@timestamp" : "2019-02-03T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/tim-gunn-jimmy-fallon_n_5c568535e4b00187b551917e",
          "category" : "COMEDY",
          "headline" : "Tim Gunn Will Never Wear This Hip Piece Of Apparel, He Tells Jimmy Fallon",
          "authors" : "Carla Baranauckas"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "-4te6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-03",
          "short_description" : "The mud-caked device was found Saturday in a shipment of potatoes from France.",
          "@timestamp" : "2019-02-03T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/grenade-hong-kong-potato_n_5c56ddf6e4b087104754477c",
          "category" : "WEIRD NEWS",
          "headline" : "World War I Grenade Discovered Among Potatoes At Hong Kong Potato Chip Factory",
          "authors" : "Dominique Mosbergen"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "_Ite6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-03",
          "short_description" : "When cuts were first announced last year President Trump called them \"disappointing.\"",
          "@timestamp" : "2019-02-03T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/gm-to-begin-laying-off-4000-salaried-workers_n_5c5642e4e4b00187b5517f17",
          "category" : "BUSINESS",
          "headline" : "General Motors About To Begin Laying Off 4,200 Salaried Workers",
          "authors" : "Mary Papenfuss"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "_Yte6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-03",
          "short_description" : "The congresswoman called upon the public to stand against politicians \"who sit in ivory towers thinking up new wars to wage.\"",
          "@timestamp" : "2019-02-03T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/tulsi-gabbard-campaign-launch_n_5c56a229e4b0871047542569",
          "category" : "POLITICS",
          "headline" : "Tulsi Gabbard Officially Kicks Off 2020 Presidential Campaign",
          "authors" : "Amy Russo"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "_ote6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-03",
          "short_description" : """Responses remind him of his dad's birther conspiracy, "s**thole countries" dig at black nations — and Rep. Steve King.""",
          "@timestamp" : "2019-02-03T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/trump-jr-gop-never-racist-tweet-gets-massive-pushback_n_5c562dc1e4b09293b204b49a",
          "category" : "POLITICS",
          "headline" : "Donald Jr. Says GOP Would Never Get Away With A Northam Scandal; Twitter Lets Him Have It",
          "authors" : "Mary Papenfuss"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "_4te6ZIBxQShm_3PTuxf",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-03",
          "short_description" : "The congresswoman called his actions \"painful + eroding to American society.\"",
          "@timestamp" : "2019-02-03T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/ocasio-cortez-northam_n_5c566fc5e4b0871047540e00",
          "category" : "POLITICS",
          "headline" : "Alexandria Ocasio-Cortez Demands Northam's Resignation: This Is 'Painful'",
          "authors" : "Amy Russo"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "AIte6ZIBxQShm_3PTu1f",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-02",
          "short_description" : "Plus: A nun in India fights church sex abuse.",
          "@timestamp" : "2019-02-02T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/huffpost-her-stories-roma-yalitza-aparicio_n_5c547f8be4b087104753097d",
          "category" : "WOMEN",
          "headline" : "HuffPost Her Stories: Mexico’s ‘Hypocritical’ Love Of Indigenous ‘Roma’ Star Yalitza Aparicio",
          "authors" : "Emily Feldman"
        }
      },
      {
        "_index" : "apps-news-heading-jendiamond",
        "_type" : "_doc",
        "_id" : "AYte6ZIBxQShm_3PTu1f",
        "_score" : 1.0,
        "_source" : {
          "date" : "2019-02-02",
          "short_description" : "But not the one that President Donald Trump is demanding.",
          "@timestamp" : "2019-02-02T00:00:00.000-08:00",
          "link" : "https://www.huffpost.com/entry/bill-maher-donald-trump-wall_n_5c557001e4b09293b2047850",
          "category" : "COMEDY",
          "headline" : "Bill Maher: America Does Need To Build A Wall",
          "authors" : "Lee Moran"
        }
      }
    ]
  }
}

```

GET apps-news-heading-jendiamond/_search

###  How many documents/hits?
What are the **Total number of hits**? 10, 000?  
The most there can be is 10,000  
"relation" : "gte". gte means _greater than or equal to_ 10,000 hits

```
  "hits" : {
    "total" : {
      "value" : 10000,
      "relation" : "gte"
    },
    "max_score" : 1.0,
```

### To get the exact total number of documents/hits. 
GET apps-news-heading-jendiamond/_search  
{ "track_total_hits": true }

This returns:
```
  "hits" : {
    "total" : {
      "value" : 209527,
      "relation" : "eq"
    },
```