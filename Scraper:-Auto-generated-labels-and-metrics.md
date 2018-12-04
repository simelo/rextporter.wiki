TODO: Document [auto-labels and auto-metrics](https://github.com/simelo/rextporter/issues/54)


## Auto generated metrics

### scrape_duration_seconds
If you are interested into use `scrape_duration_seconds` you need the set `honor_labels` to `true` according to the [scrap config](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#%3Cscrape_config%3E) to define a  behavior on how [Prometheus](http://prometheus.io/) handles conflicts between labels that are already present. If you no define this a strange behavior can appear, by add an `exported_` prefix to existing labels like in the images below:

exported metrics

[[images/metrics_endpoint.png]]

prometheus scraped result

[[images/prom_result.png]]

prometheus scraped result but with `honor_labels` to `true`

[[images/prom_result_with_honor_labels_true.png]]