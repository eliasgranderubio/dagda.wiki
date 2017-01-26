**Dagda** has a single CLI that allows to perform several sub-commands. Each sub-command has a single target, such as perform the static analysis of known vulnerabilities in docker images/containers, perform monitoring over running containers for detecting anomalous activities, retrieve the analysis history of a concrete docker image/container or perform queries over the CVEs, BIDs & Exploits database which **Dagda** needs for working. Below, the `dagda.py` usage message is shown:
```
usage: usage: dagda.py [--version] [--help] <command> [args]

Dagda Commands:
  check                 perform the analysis of known vulnerabilities in
                        docker images/containers
  docker                list all docker images/containers
  history               retrieve the analysis history for the docker images
  monitor               perform the monitoring of anomalous activities in
                        running docker containers
  start                 start the Dagda server
  vuln                  perform operations over your personal CVE, BID &
                        ExploitDB database

Optional Arguments:
  -h, --help            show this help message and exit
  -v, --version         show the version message and exit
```

First, you must start the **Dagda** server, and then, before the **Dagda** CLI usage, you must set the next environment variables as you need:
```
    export DAGDA_HOST='127.0.0.1'
    export DAGDA_PORT=5000
```

In the next subsections, the dagda sub-commands will be described in depth.
   
   * [*check*](#check-sub-command)
   * [*docker*](#docker-sub-command)
   * [*history*](#history-sub-command)
   * [*monitor*](#monitor-sub-command)
   * [*start*](#start-sub-command)
   * [*vuln*](#vuln-sub-command)

### *check* sub-command

One of the main **Dagda** targets is perform the static analysis of known vulnerabilities in docker images/containers. That is way, **Dagda** supports both, docker images which can be in the local machine o in a remote docker registries and docker running containers. Below, the `dagda.py check` usage message is shown:

```
usage: dagda.py check [-h] [-i DOCKER_IMAGE] [-c CONTAINER_ID]

Your personal docker security analyzer.

Optional Arguments:
  -h, --help            show this help message and exit
  -i DOCKER_IMAGE, --docker_image DOCKER_IMAGE
                        the input docker image name
  -c CONTAINER_ID, --container_id CONTAINER_ID
                        the input docker container id
```

For example, if you want perform an static analysis over a docker image/container, you must type:
```
    python3 dagda.py check -i jboss/wildfly
```

The expected output looks like as shown below:
```
    {
        "id": "58667994ed253915723c50e7",
        "msg": "Accepted the analysis of <jboss/wildfly>"
    }
```
The analysis can take several minutes for finishing, so be patient. If you want review the analysis report, see the [*history*](#history-sub-command) command.

### *docker* sub-command

**Dagda** has a simple docker sub-command for listing all docker images/containers. Below, the `dagda.py docker` usage message is shown:
```
usage: usage: dagda.py docker [-h] <command>

Your personal docker API.

Dagda Commands:
  containers            list all running docker containers
  images                list all docker images

Optional Arguments:
  -h, --help            show this help message and exit
```

If you want review the expected output for each command, see the [*docker service*](https://github.com/eliasgranderubio/dagda/wiki/REST-API#docker-service) REST API.

### *history* sub-command

When you use **Dagda** for performing static analysis in docker images/containers in a CI environment or for monitoring running containers to detect anomalous activity, maybe you want to compare the reports performed in different times of a concrete docker image. That is way, the docker analysis history is supported by **Dagda**. Below, the `dagda.py history` usage message is shown:

```
usage: dagda.py history [-h] [IMAGE_NAME] [--id REPORT_ID]

Your personal docker security analyzer history.

Positional Arguments:
  IMAGE_NAME            the full analysis history for the requested docker image name
                        will be shown ordered by descending date. If the image name is
                        not present, a full analysis history resume will be shown

Optional Arguments:
  -h, --help            show this help message and exit
  --id REPORT_ID        the report with this id will be shown
```

For example, if you want review the full history of a concrete docker analysis, included all static analysis and all runtime monitoring, you must type:
```
    python3 dagda.py history <DOCKER_IMAGE_NAME_HERE>
```

On the other hand, if you have the `58667994ed253915723c50e7` analysis id for the `jboss/wildfly` docker image name, when you type `python3 dagda.py history jboss/wildfly --id 58667994ed253915723c50e7`, the expected output looks like as shown below.
```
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
                        "is_vulnerable": false,
                        "product": "sqlite",
                        "version": "3.7.17",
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
```

Finally, if you want retrieve a resume of the full history including static and runtime analysis, you must type `python3 dagda.py history` (without any arguments). The expected output looks like as shown below:
```
    [{
        "anomalies": 0,
        "image_name": "jboss/wildfly",
        "libs_vulns": 9,
        "os_vulns": 42,
        "reportid": "58790707ed253944951ec5ba",
        "start_date": "2017-01-13 17:01:09.072675",
        "status": "Completed"
    }, {
        "anomalies": 0,
        "image_name": "mongo",
        "libs_vulns": 0,
        "os_vulns": 0,
        "reportid": "58790611ed25393b1b299558",
        "start_date": "2017-01-13 16:53:37.001113",
        "status": "Analyzing"
    }, {
        "anomalies": 2,
        "image_name": "jboss/wildfly",
        "libs_vulns": 0,
        "os_vulns": 0,
        "reportid": "586f7a48ed25397777c67dea",
        "start_date": "2017-01-06 11:06:48.541235",
        "status": "Monitoring"
    }]
```

### *monitor* sub-command
Another of the main **Dagda** targets is perform the monitoring of runtime docker containers for detecting anomalous activities. Below, the `dagda.py monitor` usage message is shown:

```
usage: dagda.py monitor [-h] CONTAINER_ID [--start] [--stop]

Your personal docker security monitor.

Positional Arguments:
  CONTAINER_ID          the input docker container id

Optional Arguments:
  -h, --help            show this help message and exit
  --start               start the monitoring over the container with 
                        the input id
  --stop                stop the monitoring over the container with the 
                        input id             
```

For example, if you want perform the monitoring over a running docker container, you must type:
```
    python3 dagda.py monitor 69dbf26ab368 --start
```

The expected output looks like as shown below:
```
	{
      "id": "586f7631ed25396a829baaf4",
      "image_name": "jboss/wildfly",
      "msg": "Monitoring of docker container with id <69dbf26ab368> started"
	}
```
You can stop the monitoring when you want if you type:
```
    python3 dagda.py monitor 69dbf26ab368 --stop
```

The expected output when you stop the monitoring over a running container looks like as shown below:
```
  {
      "id": "586f7631ed25396a829baaf4",
      "image_name": "jboss/wildfly",
      "timestamp": "2017-01-06 10:49:21.212508",
      "status": "Completed",
      "runtime_analysis": {
          "container_id": "69dbf26ab368",
          "start_timestamp": "2017-01-06 10:49:21.212508",
          "stop_timestamp": "2017-01-06 10:50:16.343847",
          "anomalous_activities_detected": {
              "anomalous_counts_by_severity": {
                  "Warning": 2
              },
              "anomalous_activities_details": [{
                  "output": "10:49:47.492517329: Warning Unexpected setuid call by non-sudo, non-root program (user=<NA> command=ping 8.8.8.8 uid=<NA>) container=thirsty_spence (id=69dbf26ab368)",
                  "priority": "Warning",
                  "rule": "Non sudo setuid",
                  "time": "2017-01-06 10:49:47.492516"
              }, {
                  "output": "10:49:53.181654702: Warning Unexpected setuid call by non-sudo, non-root program (user=<NA> command=ping 8.8.4.4 uid=<NA>) container=thirsty_spence (id=69dbf26ab368)",
                  "priority": "Warning",
                  "rule": "Non sudo setuid",
                  "time": "2017-01-06 10:49:53.181653"
              }]
          }
      }
  }
```

If you want review all your reports, see the [*history*](#history-sub-command) command.

### *start* sub-command

**Dagda** can run in a standalone server mode and allows its use by REST API. Below, the `dagda.py start` usage message is shown:
```
usage: dagda.py start [-h] [--server_host SERVER_HOST] [--server_port SERVER_PORT]
                  [--mongodb_host MONGODB_HOST] [--mongodb_port MONGODB_PORT]
                  [--falco_rules_file RULES_FILE]

The Dagda server.

Optional Arguments:
  -h, --help            show this help message and exit
  -s SERVER_HOST, --server_host SERVER_HOST
                        address/interface where the server binds itself. By
                        default, Dagda server binds to '127.0.0.1'
  -p SERVER_PORT, --server_port SERVER_PORT
                        port where the server binds itself. By default, the
                        Dagda server port is 5000
  -m MONGODB_HOST, --mongodb_host MONGODB_HOST
                        address/interface where the MongoDB is listening. By
                        default, MongoDB server is set to '127.0.0.1'
  -mp MONGODB_PORT, --mongodb_port MONGODB_PORT
                        port where the MongoDB is listening. By default, the
                        MongoDB port is set to 27017
  --falco_rules_file    sysdig/falco custom rules file (See 'Falco Rules' wiki
                        page [https://github.com/draios/falco/wiki/Falco-Rules]
                        for details)
```

If you want know the **Dagda** REST API, see the [REST API](https://github.com/eliasgranderubio/dagda/wiki/REST-API) wiki page.

### *vuln* sub-command

**Dagda** needs its own CVEs, BIDs & Exploits database for performing queries over it during the docker images/containers analysis and, in this way, be able to generate the report for each analysis. That is way, the `dagda.py vuln --init` command must be executed the first for populating the database.

On the other hand, you can perform queries over the database in the same way that **Dagda**. Below, the `dagda.py vuln` usage message is shown:
```
usage: dagda.py vuln [-h] [--init] [--init_status]
                  [--bid BID] [--cve CVE] [--exploit_db EXPLOIT_DB]
                  [--product PRODUCT] [--product_version PRODUCT_VERSION]

Your personal CVE, BID & ExploitDB database.

Optional Arguments:
  -h, --help            show this help message and exit
  --init                initializes your local database with all CVEs provided
                        by NIST publications, all BugTraqs Ids (BIDs)
                        downloaded from the "http://www.securityfocus.com/"
                        pages (See my project "bidDB_downloader"
                        [https://github.com/eliasgranderubio/bidDB_downloader]
                        for details) and all exploits from Offensive Security
                        Exploit Database. If this argument is present, all
                        CVEs, BIDs and exploits of your local database will be
                        updated.
  --init_status         retrieves the initialization status
  --bid BID             all product with this BugTraq Id (BID) vulnerability
                        will be shown
  --cve CVE             all products with this CVE vulnerability will be shown
  --exploit_db EXPLOIT_DB
                        all products with this Exploit_DB Id vulnerability
                        will be shown
  --product PRODUCT     all CVE/BID vulnerabilities and exploits of this
                        product will be shown
  --product_version PRODUCT_VERSION
                        extra filter for product query about its CVE/BID
                        vulnerabilities and exploits. If this argument is
                        present, the "--product" argument must be present too
```
 
As you can see in the previous usage message, you can perform queries by CVE, BID or Exploit_DB, or by product and product version (Keep in mind that `--product_version` is a optional argument when you query by `--product`). A usage example would be the next one: 
```
    python3 dagda.py vuln --product openldap --product_version 2.2.20
```

The expected output for the previous query is shown below:
```
    [
        "CVE-2005-4442",
        "CVE-2006-2754",
        "CVE-2006-5779",
        "CVE-2006-6493",
        "CVE-2007-5707",
        "CVE-2007-5708",
        "CVE-2011-4079",
        "BID-83610",
        "BID-83843"
    ]
```

#### Database contents

When you perform the `dagda.py vuln --init` command for populating the database, a MongoDB database called `vuln_database` is created. In this database there are 3 collections:

* cve (Common Vulnerabilities and Exposure items) - source NVD NIST
* bid (BugTraqs Ids items from `http://www.securityfocus.com/`) - source [bidDB_downloader](https://github.com/eliasgranderubio/bidDB_downloader)
* exploit_db (Offensive Security - Exploit Database) - source [Offensive Security](https://github.com/offensive-security/exploit-database)