# Endpoints

`GET /api/search?q=:terms&p=:page` - Returns list of banks maximum of 10 items which matches the given `terms`.`terms` can be either phrase or a single word with minimum of three characters.
* `q` - Query string phrase or word to search for. (minimum 3 characters)
* `p` - Page number

## Response
* `total_results_pages` - Total available pages. (Integer)
* `more_results` - Is more results available. (Boolean)
* `page` - Current page number. (Integer)
* `took` - Time took to query the results. (String)
* `results` - Array of bank items.
  * `id` - Item id. (Integer)
  * `score` - Score of the item. (Float)
  * `fields` - Bank fields.
    * `IFSC`        
    * `MICR`            
    * `abbreviation`            
    * `address`            
    * `branch`            
    * `city`            
    * `contact`            
    * `district`            
    * `name`            
    * `state` 

## Sample response
```
{
  "total_results_pages": 100,
  "more_results": true,
  "page": 34,
  "took": "7.611046ms",
  "results": [
    {
      "id": "24197",
      "score": 0.9822107266174269,
      "fields": {
      "IFSC": "SBIN0003953",
      "MICR": "636002009",
      "abbreviation": "SBI",
      "address": "BY 99 Ksp Nagar, Trichy Main Roaddist Salem, Tamilnadu - 636203",
      "branch": "Mallur, Salem",
      "city": "Salem",
      "contact": "",
      "district": "Salem",
      "name": "State Bank of India",
      "state": "Tamil Nadu"
    },...,...]
}
```