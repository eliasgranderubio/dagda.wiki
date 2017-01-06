When you start the **Dagda** server, it gives you full access to **Dagda** via REST API. Every aspect of **Dagda** can be controlled via this API. The **Dagda** CLI uses the REST API to access **Dagda**.

See the [*start* sub-command](https://github.com/eliasgranderubio/dagda/wiki/CLI-Usage#start-sub-command) for knowning how to start **Dagda** server.

At the moment, the REST API has the next services shown below:
* **[*check* service](#check-service)**
   * [check/images/&lt;path:image_name>](#checkimagespathimage_name)
   * [check/containers/&lt;string:container_id>](#checkcontainersstringcontainer_id)
* **[*history* service](#history-service)**
   * [history/&lt;path:image_name>](#historypathimage_name)
* **[*monitor* service](#monitor-service)**
   * [monitor/containers/&lt;string:container_id>/start](#monitorcontainersstringcontainer_idstart)
   * [monitor/containers/&lt;string:container_id>/stop](#monitorcontainersstringcontainer_idstop)
* **[*vuln* service](#vuln-service)**
   * [vuln/init](#vulninit)
   * [vuln/init-status](#vulninit-status)
   * [vuln/bid/&lt;int:bid_id>](#vulnbidintbid_id)
   * [vuln/cve/&lt;string:cve_id>](#vulncvestringcve_id)
   * [vuln/exploit/&lt;int:exploit_id>](#vulnexploitintexploit_id)
   * [vuln/products/&lt;string:product>(/&lt;string:version>)](#vulnproductsstringproductstringversion)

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
#### check/images/&lt;path:image_name>
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Performs an analysis over a docker image.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>POST</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>check/images/&lt;path:image_name></td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 202 Accepted<pre>
{
    "id": "58667994ed253915723c50e7",
    "msg": "Accepted the analysis of &lt;IMAGE_NAME>"
}</pre>
    </td>
  </tr>
</table>
#### check/containers/&lt;string:container_id>
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Performs an analysis over a running docker container.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>POST</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>check/containers/&lt;string:container_id></td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 202 Accepted<pre>
{
    "id": "58667994ed253915723c50e7",
    "msg": "Accepted the analysis of &lt;IMAGE_NAME> with id: &lt;CONTAINER_ID>"
}</pre>
    </td>
  </tr>
</table>

### *history* service
#### history/&lt;path:image_name>
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Gets the full analysis history for the requested docker image name.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>GET</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>history/&lt;path:image_name></td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td><b>id:</b> optional filter for getting only the report with this id</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 200 OK<pre>
[
   {
      "id": "58667994ed253915723c50e7",
      "image_name": "jboss/wildfly",
      "status": "Completed",
      "timestamp": "2016-12-14 13:17:12.802486",
      "static_analysis": {
          "os_packages": {
             "total_os_packages": 182,
             "vuln_os_packages": 41,
             "ok_os_packages": 141,
             "os_packages_details": [
                {
                   "product": "sed",
                   "version": "4.2.2",
                   "is_vulnerable": false,
                   "vulnerabilities": []
                },
                {
                   "product": "grep",
                   "version": "2.20",
                   "is_vulnerable": true,
                   "vulnerabilities": [
                      "CVE-2015-1345"
                   ]
                },
                {
                   "product": "lua",
                   "version": "5.1.4",
                   "is_vulnerable": true,
                   "vulnerabilities": [
                      "CVE-2014-5461",
                      "BID-34237"
                   ]
                },
                [...]
                , {
                   "product": "sqlite",
                   "version": "3.7.17",
                   "is_vulnerable": false,
                   "vulnerabilities": []
                }
             ]
          },
          "prog_lang_dependencies": {
             "vuln_dependencies": 9,
             "dependencies_details": {
                "java": [
                   {
                      "product": "xalan-java",
                      "version": "2.5.2",
                      "vulnerabilities": [
                         "CVE-2014-0107",
                         "BID-30591",
                         "BID-32862",
                         "BID-66397"
                      ]
                   },
                   {
                      "product": "jboss_wildfly_application_server",
                      "version": "-",
                      "vulnerabilities": [
                         "CVE-2014-0018"
                      ]
                   },
                   [...]
                   , {
                      "product": "jboss_weld",
                      "version": "3.0.0",
                      "vulnerabilities": [
                         "CVE-2014-8122",
                         "BID-74252"
                      ]
                   }
                ],
                "js": [],
                "nodejs": [],
                "php": [],
                "python": [
                   {
                      "product": "lxml",
                      "version": "1.0.1",
                      "vulnerabilities": [
                         "CVE-2014-3146"
                      ]
                   }
                ],
                "ruby": []
             }
          }
       }
   }
]</pre>
    </td>
  </tr>
</table>

### *monitor* service
#### monitor/containers/&lt;string:container_id>/start
TO-DO

#### monitor/containers/&lt;string:container_id>/stop

### *vuln* service
#### vuln/init
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Initializes or updates the vulnerabilities database.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>POST</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>vuln/init</td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 202 Accepted<pre>
{
    "msg": "Accepted the init db request"
}</pre>
    </td>
  </tr>
</table>
#### vuln/init-status
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Returns the initialization status of the vulnerabilities database.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>GET</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>vuln/init-status</td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 200 OK<pre>
{
    "status": "Updated", 
    "timestamp": "2016-12-31 12:32:14.381080"
}</pre>
    </td>
  </tr>
</table>
#### vuln/bid/&lt;int:bid_id>
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Gets the vulnerable products by BID.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>GET</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>vuln/bid/&lt;int:bid_id></td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 200 OK<pre>
[
    { 
    	"product" : "&lt;PRODUCT_NAME>", 
        "version" : "&lt;PRODUCT_VERSION>"
    },
    { 
    	"product" : "&lt;PRODUCT_NAME>", 
        "version" : "&lt;PRODUCT_VERSION>"
    }
]</pre>
    </td>
  </tr>
</table>
#### vuln/cve/&lt;string:cve_id>
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Gets the vulnerable products by CVE.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>GET</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>vuln/cve/&lt;string:cve_id></td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 200 OK<pre>
[
    { 
    	"vendor" : "&lt;PRODUCT_VENDOR>",
    	"product": "&lt;PRODUCT_NAME>", 
        "version": "&lt;PRODUCT_VERSION>",
        "year" : "&lt;CVE_YEAR>"
    },
    { 
    	"vendor" : "&lt;PRODUCT_VENDOR>",
    	"product": "&lt;PRODUCT_NAME>", 
        "version": "&lt;PRODUCT_VERSION>",
        "year" : "&lt;CVE_YEAR>"
    }
]</pre>
    </td>
  </tr>
</table>
#### vuln/exploit/&lt;int:exploit_id>
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Gets the vulnerable products by ExploitDB Id.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>GET</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>vuln/exploit/&lt;int:exploit_id></td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 200 OK<pre>
[
    { 
    	"product" : "&lt;PRODUCT_NAME>", 
        "version" : "&lt;PRODUCT_VERSION>"
    },
    { 
    	"product" : "&lt;PRODUCT_NAME>", 
        "version" : "&lt;PRODUCT_VERSION>"
    }
]</pre>
    </td>
  </tr>
</table>
#### vuln/products/&lt;string:product>(/&lt;string:version>)
<table style="width:100%"> 
  <tr>
    <td align="right">DESCRIPTION</td>
    <td>Gets the CVEs, BIDs and Exploit_DB Ids by product and version.</td>
  </tr>
  <tr>
    <td align="right">METHOD</td>
    <td>GET</td>
  </tr>
  <tr>
    <td align="right">URL</td>
    <td>vuln/products/&lt;string:product>(/&lt;string:version>)</td>
  </tr>
  <tr>
    <td align="right">PARAMETERS</td>
    <td>None</td>
  </tr>
  <tr>
    <td align="right" valign="top">RETURNS</td>
    <td>HTTP/1.1 200 OK<pre>
[
    "CVE-&lt;CVE_ID_1>",
    "CVE-&lt;CVE_ID_2>", 
    "CVE-&lt;CVE_ID_3>", 
    "BID-&lt;BID_ID_1>", 
    "BID-&lt;BID_ID_2>", 
    "EXPLOIT_DB_ID-&lt;EXPLOIT_DB_ID_1>"
]</pre>
    </td>
  </tr>
</table>