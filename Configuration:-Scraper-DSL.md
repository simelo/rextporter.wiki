
# Service scraper DSL

[Rextporter](https://github.com/simelo/rextporter) retrieves data exported by multiple services so as to extract metrics. The scraper uses [toml files](https://github.com/toml-lang/toml) to determine the location of values that should be extracted. This is the default configuration format, but also turns out to be cryptic. The tool supports a more readable configuration language, documented hereinafter.

# Example config file

Let's analyze first an example configuration for scraping (part of) the [Skycoin REST API](https://github.com/skycoin/skycoin/tree/master/src/api).

```
DATASET
    FOR SERVICE skycoin
    FOR STACK   skyfiber   

    DEFINE AUTH rest_csrf AS "skyauth"
        SET "url" TO "/api/v1/csrf"
        SET "method" TO "GET"
        SET "header" TO "X-CSRF-Token"
        SET "json_path" TO "csrf_token"

    EMBED '/api/v2/metrics'

    GET rest_endpoint FROM '/api/v1/health'
        AUTH "skyauth"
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

    GET rest_endpoint AT '/api/v1/network/connections'
        AUTH "skyauth"
        EXTRACT USING "jsonpath"
            METRIC
                NAME "skycoin_pex_connections"
                TYPE COUNTER_VECTOR
                LABELS "state", "outgoing", "listen_port", "user_agent",
                       "is_trusted", "burn_factor", "max_txn_size",
                       "max_decimals", "height"
                SET "path" TO "connections[*]"
                SET "label_path:is_trusted"   TO "is_trusted_peer"
                SET "label_path:burn_factor"  TO "unconfirmed_verify_transaction.burn_factor"
                SET "label_path:max_txn_size" TO "unconfirmed_verify_transaction.max_transaction_size"
                SET "label_path:max_decimals" TO "unconfirmed_verify_transaction.max_decimals"

```

TODO: Explain example

# Full BNF representation

```
TODO: Grammar BNF
```

