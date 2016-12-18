## CLI Usage

**Dagda** has a single CLI that allows to perform several sub-commands. Each sub-command has a single target, such as perform the analysis of known vulnerabilities in docker images/containers, retrieve the analysis history for a concrete docker image/container or perform queries over the CVEs, BIDs & Exploits database which **Dagda** needs for working. Below, the `dagda.py` usage message is shown:
```
usage: dagda.py [--version] [--help] <command> [args]

Dagda Commands:
  vuln                  perform operations over your personal CVE, BID &
                        ExploitDB database
  check                 perform the analysis of known vulnerabilities in
                        docker images/containers
  history               retrieve the analysis history for the docker images

Optional Arguments:
  -h, --help            show this help message and exit
  -v, --version         show the version message and exit
```

In the next subsections, the dagda sub-commands will be described in depth.

   * [*vuln*](#vuln-sub-command)
   * [*check*](#check-sub-command)
   * [*history*](#history-sub-command)

### *vuln* sub-command

**Dagda** needs its own CVEs, BIDs & Exploits database for performing queries over it during the docker images/containers analysis and, in this way, be able to generate the report for each analysis. That is way, the `dagda.py vuln --init` command must be executed the first for populating the database.

On the other hand, you can perform queries over the database in the same way that **Dagda**. Below, the `dagda.py vuln` usage message is shown:
```
usage: dagda.py vuln [-h] [--init]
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
                        removed and then, will be inserted again with all
                        updated CVEs, BIDs and exploits.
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

### *check* sub-command

TO-DO

### *history* sub-command

When you use **Dagda** for performing analysis in docker images/containers in a CI environment, maybe you want to compare the reports performed in different times of a concrete docker image. That is way, the docker analysis history is supported by **Dagda**. Below, the `dagda.py history` usage message is shown:

```
usage: dagda.py history [-h] IMAGE_NAME

Your personal docker security analyzer history.

Positional Arguments:
  IMAGE_NAME     the analysis history for the requested docker image name will
                 be shown ordered by descending date

Optional Arguments:
  -h, --help     show this help message and exit
```

For example, if you want review the history of a concrete docker analysis, you must type:
```
    python3 dagda.py history <DOCKER_IMAGE_NAME_HERE>
```