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

### *vuln* sub-command

TO-DO

### *check* sub-command

TO-DO

### *history* sub-command

TO-DO