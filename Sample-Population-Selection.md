

## Population Qualifications
* `start_times` Datetime that the sample begins ("YYYY-MM-DDTHH:mm:SSZ")
* `duration` Number of days to cover within the sample
* `sites` M-Lab site
* `site_countries` M-Lab sites in country (ISO Alpha-2)
* `client_countries` Client country (ISO Alpha-2)
* `client_providers` Client Internet Service Provider (ASN Match with hardcoded shortcuts)

## Rules
* Qualifiers with more than one value will be treated as datasets.
* Must have at least `start_time` and `duration` qualifiers – can have all qualifiers
* Selectors with multiple qualifiers are processed with a logical AND between them

## Selector File

```
{
    ...
    "sites": ["lga01", "lga02"],
    "client_providers": ["comcast", "verizon", "cablevision"],
    "start_times": ["2014-02-01T00:00:00Z"],
    "duration": "30d",
    ...
}
```

## Telescope Internal Specification

`selector.population` (dict) the values specified within the Selector file, if not present then set to None. 

if _qualifier_ in selector.population and selector.population[_qualifier_] != None: passable\__qualifier\__value = preprocess\__qualifier_\(selector.population[_qualifier_])

### Passing to BigQuery

*Currently*
```
  query_generator = telescope.query.BigQueryQueryGenerator(start_time_datetime,
                                                     end_time_datetime,
                                                     selector.metric,
                                                     selector.mlab_project,
                                                     server_ips,
                                                     network_lookup_found_blocks)
```  