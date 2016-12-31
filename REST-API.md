When you start the **Dagda** server, it gives you full access to **Dagda** via REST API. Every aspect of **Dagda** can be controlled via this API. The **Dagda** CLI uses the REST API to access **Dagda**.

See the [*start* sub-command](https://github.com/eliasgranderubio/dagda/wiki/CLI-Usage#start-sub-command) for knowning how to start **Dagda** server.

At the moment, the REST API has the next services shwon below:
* [*check* service](#check-service)
   * check/images/<path:image_name>
   * check/containers/<string:container_id>
* [*history* service](#history-service)
   * history/<path:image_name>
* [*vuln* service](#vuln-service)
   * vuln/init
   * vuln/init-status
   * vuln/bid/<int:bid_id>
   * vuln/cve/<string:cve_id>
   * vuln/exploit/<int:exploit_id>
   * vuln/products/<string:product>
   * vuln/products/<string:product>/<string:version> 


## Version Prefix
All API routes are prefixed with `/v1/`.

**Backwards compatibility:** At the current version, **Dagda** does not yet promise backwards compatibility even with the v1 prefix.

## HTTP Status Codes

The following HTTP status codes are used throughout the API.
* `200` - Success with data.
* `202` - Success, the request has been accepted for processing, but the processing has not been completed.
* `400` - Invalid request, missing or invalid data.
* `404` - Invalid path or requested resource not found.
* `500` - Internal server error. An internal error has occurred, try again later. If the error persists, report a bug.

## REST API Services

### *check* service

TO-DO

### *history* service

TO-DO

### *vuln* service

TO-DO
