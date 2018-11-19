
# Service scraper DSL

[Rextporter](https://github.com/simelo/rextporter) retrieves data exported by multiple services so as to extract metrics. The scraper uses configuration [toml files](https://github.com/toml-lang/toml) to determine the location of values that should be extracted. This is the default configuration format, but also turns out to be cryptic. The tool supports a more readable configuration language, documented hereinafter.

TODO: Document DSL