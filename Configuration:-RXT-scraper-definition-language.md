
# Service scraper DSL

[Rextporter](https://github.com/simelo/rextporter) retrieves data exported by multiple services so as to extract metrics. The scraper uses [toml files](https://github.com/toml-lang/toml) to determine the location of values that should be extracted. This is the default configuration format, but also turns out to be cryptic. The tool supports a more readable configuration language, documented hereinafter.

# Example RXT scrapper specification

Let's analyze first an example configuration for scraping (part of) the [Skycoin REST API](https://github.com/skycoin/skycoin/tree/master/src/api).

```
# Sample .RXT file with scraping rules for the Skycoin REST API

DATASET
    FOR SERVICE skycoin
    FOR STACK   skyfiber   

    DEFINE AUTH rest_csrf AS "skyauth"
        SET "url" TO "/api/v1/csrf"
        SET "method" TO "GET"
        SET "header" TO "X-CSRF-Token"
        SET "json_path" TO "csrf_token"

    GET forward_metrics FROM '/api/v2/metrics'
        SET "prefix" TO "skycoinexample"

    GET rest_api FROM '/api/v1/health'
        SET "auth" TO "skyauth"
        EXTRACT USING "jsonpath"
            METRIC
                NAME "skycoin_auth_csrf_enabled"
                TYPE GAUGE
                SET "path" TO "csrf_enabled"
            METRIC
                NAME "skycoin_blockchain_burn_factor"
                TYPE COUNTER
                SET "path" TO "user_verify_transaction.burn_factor"
            METRIC
                NAME "skycoin_blockchain_block_head"
                TYPE COUNTER
                SET "path" TO "blockchain.head.seq"

    GET rest_api FROM '/api/v1/network/connections'
        SET "auth" TO "skyauth"
        EXTRACT USING "jsonpath"
            METRIC
                NAME "skycoin_pex_connections"
                TYPE COUNTER
                LABELS "state", "outgoing", "listen_port", "user_agent",
                       "is_trusted", "burn_factor", "max_txn_size",
                       "max_decimals", "height"
                SET "path" TO "connections[*]"
                SET "label_path:is_trusted"   TO "is_trusted_peer"
                SET "label_path:burn_factor"  TO "unconfirmed_verify_transaction.burn_factor"
                SET "label_path:max_txn_size" TO "unconfirmed_verify_transaction.max_transaction_size"
                SET "label_path:max_decimals" TO "unconfirmed_verify_transaction.max_decimals"

```

A scraping specification file is saved in plain text files with `.rxt` extension.
All characters following `#` char are ignored and considered as comments.
Scraper declaration should always start with `DATASET` keyword followed by
`SERVICE` and/ or `STACK` sections. The later belong in dataset definition body
(determined by indentation) and specify the services this specification
can be applied upon. In this particular case the rules are suitable for scraping
`skycoin` node instances as well as any other fiber coin service as long as it will
be tagged as `skyfiber`. SkyFiber coins are customzed altcoin clones powered by
Skycoin technology stack and thereby expose the same REST API endpoints.

Multiple sections may be included in dataset body. In the example `DEFINE` section
is used to declare the authentication mechanism (i.e. `AUTH`) to be used when
interacting with the services . The `AUTH` data could be specified inside every
section that follows, but that would be tedious to write and maintain, hence the
need for reusability. The first line states that this authenticator instance will be
referred to by name as `skyauth`, and that `rest_csrf` strategy should be
used to authenticate against the target service. In a few words this means that
CSRF tokens will be obtained by sending a request to a URL with `GET` method.
The response will be a JSON object including an access token in `csrf_token` field
which should be set in `X-CSRF-Token` header of all subsequent HTTP requests
forwarded to the service. All these parameters are specified in
`SET <param> TO <value>` clauses inside `DEFINE` section body.

Scraping rules are specified in `GET` and `POST` sections. The whole structure of the
section dependes on the scraper type declared. In the example both `rest_api` and
`forward_metrics` are used. The former is used to scrape data exposed by an external
REST API whereas the later instructs the scraper to retrieve Prometheus metrics
exported by the service and merge them with the other metrics defined for the
data set.

In a way similar to aforementioned `DEFINE` section, both `GET` and `POST` support 
scraper customization via a series of `SET` clauses. Some options may have special
meanings. For instance, all scrappers requesting HTTP URLs should comply to the
convention that options names starting with `HTTP_` prefix are reserved for specifying
HTTP header values. Other features may add other headers (e.g. see `AUTH` above).
Another notable example for HTTP scrappers are options starting with `PARAM` prefix.
Those may be used to specify URL parameters (for `GET`) or key value pairs in
HTTP request body (for `POST`). On the other hand, `auth` option is reserved to bind
the name of an authenticator to the scraper, should this be needed to access the
service. Other options may have a special meaning for each scrapper. For instance,
`forward_metrics` accepts a `prefix` option. Its value is used to prepend a string
to the name of the metrics scraped from the source. If missing then the name of the
service being scrapped will be used by default.

Raw data obtained from third-party services may contain a non-trivial amount of
values distributed in arbitrary ways. These transformations are specified in
`EXTRACT` sections included in the body of `GET` and `POST`. The type of
extractor must be specified. In the example, since responses of Skycoin REST API
return JSON data, individual metrics are sundered out by `jsonpath` extractor.

The body of `EXTRACT` section typically includes a number of `METRIC` definitions.
Each one of them must have `NAME`, and `TYPE` clauses. Presence of `DESCRIPTION`
is optional. Likewise, the inclusion of optional `LABELS` clause transform the
metric into a vector. If missing then target metric is bound to a single value.
As usual `METRIC` sections support `SET` clauses. In the example they are used to
specify the path to the object containing the value of the metric (i.e. `path`)
and, for vectors, the path to the field containing the value for a given label
relative to aforementioned root object (e.g. `label_path:is_trusted`). In other
words the `jsonpath` extractor will locate the object at `path` and, in case of
vectors, for each label it will start a second search for values included in
that object at path `label_path:<label_name>`. Notice that all labels might not
require a corresponding path expression explicitly declared since the scrapper
falls back to using label name for this purpose. That's the case of `state` in
sample dataset definition, for instance.

# BNF representation

The grammar relies on the following lexical tokens:

- `KEY` : Language keywords
- `BLK` : Indentation. Marks end of line and start of a new block
- `EOL` : End of line and continuation of indentation for the same block
- `EOB` : End of block
- `BIE` : Indentation error. Unexpected number of leading whitespace chars
- `STR` : String constant, enclosed within quotes
- `VAR` : Variable name
- `IGN` : Comments are ignored
- `PNC` : Punctuator. Usually made out of non-alphanumeric characters

In the BNF grammar included below keywords and punctuators are written
as strings enclosed in single quote `'` characters.

```

DATASET         ::= 'DATASET' BLK MAIN_BLOCK EOL
MAIN_BLOCK      ::= MAIN_SECTION [ EOL MAIN_SECTION ]...
MAIN_SECTION    ::= SERVICE_CLAUSE
                  | STACK_CLAUSE
                  | DEFINE_SECTION
                  | SOURCE_SECTION
                  | OPTIONS_BLOCK
SERVICE_CLAUSE  ::= 'FOR SERVICE' ID [ ID ]...
STACK_CLAUSE    ::= 'FOR STACK' ID [ ID ]...
DEFINE_SECTION  ::= DEFINE_VERB VAR 'AS' ID [ BLK OPTIONS_BLOCK EOB ]
DEFINE_VERB     ::= 'DEFINE AUTH'
SOURCE_SECTION  ::= SOURCE_VERB VAR 'FROM' STR [ BLK SOURCE_BLOCK EOB ]
SOURCE_VERB     ::= 'GET'
                  | 'POST'
SOURCE_BLOCK    ::= SSECTION [ EOL SSECTION ]...
SSECTION        ::= EXTRACT_BLOCK
                  | OPTIONS_BLOCK
EXTRACT_BLOCK   ::= 'EXTRACT USING' ID EBLOCK
EBLOCK          ::= ESECTION [ EOL ESECTION ]...
ESECTION        ::= METRIC_BLOCK
                  | OPTIONS_BLOCK
METRIC_BLOCK    ::= METRIC_SECTION [ EOL METRIC_SECTION ]...
METRIC_SECTION  ::= 'METRIC' BLK MBLOCK EOB
MBLOCK          ::= MSECTION [ EOL MSECTION ]...
MSECTION        ::= MFIELD_CLAUSE
                  | OPTIONS_BLOCK
MFIELD_CLAUSE   ::= MFIELD
                  | MTYPE
                  | MLABELS
MTYPE           ::= 'TYPE' MTYPE_VALUE
MTYPE_VALUE     ::= 'GAUGE'
                  | 'COUNTER'
                  | 'HISTOGRAM'
                  | 'SUMMARY'
MFIELD          ::= MFIELD_NAME STR
MFIELD_NAME     ::= 'NAME'
                  | 'DESCRIPTION'
MLABELS         ::= 'LABELS' STRING_LIST
STRING_LIST     ::= STR [ ',' STR ]...
OPTIONS_BLOCK   ::= SET_CLAUSE [ EOL SET_CLAUSE ]...
SET_CLAUSE      ::= 'SET' STR 'TO' STR
ID              ::= VAR
                  | STR

```

