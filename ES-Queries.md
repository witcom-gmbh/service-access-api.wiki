curl -X GET "es:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "bool": {
    "filter": [ 
        { "term":  { "source": "RMDB" }},
        { "term":  { "sourceId": "GU5NNXZET8W0UI" }}
      ]
      
    }
  }
}
'

curl -X GET "localhost:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "multi_match": {
      "query": "wilhelmstrasse 18 wiesbaden",
      "type": "bool_prefix",
      "fields": [
        "addresses.fullAddress",
        "addresses.fullAddress._2gram",
        "addresses.fullAddress._3gram"
      ]
    }
  }
}
'



curl -X GET "localhost:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "query_string": {
      "fields": [
        "addresses.streetName"
      ],
      "query": "Wilhelm"
    }
  }
}
'

curl -X GET "localhost:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "match_phrase_prefix": {
      "fields": [
        "addresses.fullAddress"
      ],
      "query": "Wilhelm"
    }
  }
}
'

curl -X GET "localhost:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "multi_match": {
      "query": "wilhelm",
      "type": "bool_prefix",
      "fields": [
        "addresses.fullAddress",
        "addresses.fullAddress._2gram",
        "addresses.fullAddress._3gram"
      ]
    }
  }
}
'


curl -X GET "localhost:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "match_phrase_prefix": {
      "addresses.fullAddress": "Wilhelm"
    }
  }
}
'

curl -X GET "localhost:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "multi_match" : {
      "query":      "wilhelm",
      "type":       "phrase_prefix",
      "fields":     [ "ddresses.streetName", "ddresses.city" ]
    }
  }
}
'



curl -X GET "es:9200/location/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "multi_match": {
      "query": "wilhelmstrasse",
      "fields": [
        "addresses.city",
        "addresses.streetName",
        "addresses.houseNo"
      ],
      "type": "most_fields"
    }
  }
}
'
