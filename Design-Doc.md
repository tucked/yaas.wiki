# Feature Proposals

## Ambari Shell Parity

Remaining:
* hello - Prints a simple elephant to the console
  * **rejected (This PoC needs to be removed.)**
* host components - Lists the components assigned to the selected host
  * [DISCUSS] This is interesting. I think it would be cool to have, but we have no concept of a "selected" host... maybe we could do something like `yaas host <ip|fqdn> components` (or maybe `--ip`/`--fqdn`)? This kinda gets at a deeper issue too... at what point do we defer to the Ambari WUI? I would think never and that an "Ambari shell" would be able to be a complete replacement for the WUI. Thoughts? @dmtucker
    * +1 I like the first one @karth295
* service components - Lists all services with their components
* service list - Lists the available services
* services start - Starts all the services
* services stop - Stops all the running services
* tasks - Lists the Ambari tasks

## Other

* blueprint create - Generate a blueprint

# yaas

Implement in Python 2 with interoperability with Python 3 in mind.
* Use `from __future__ import print_function` and `print()`.
* Use `.items()` instead of `.iteritems()`.

## help

```
$ yaas help
usage: yaas ...
$ yaas --help
usage: yaas ...
```

## version

```
$ yaas version
x.x.x
$ yaas --version
x.x.x
```

## --verbose

```
$ yaas --verbose ...
(request + response)
```

# Server API Commands

All API commands require setting these environment variables or specifying them to any command:
* `YAAS_SERVER_URL`--the url of your ambari server.
  * Example: http://ambari.server:8080/
  * Default: *none* (This is required.)
  * Command line override: `--server`
* `YAAS_USER`--the user to auth with your ambari server.
  * Example: l337u53r
  * Default: admin
  * Command line override: `--user`
* `YAAS_PASSWORD`--the url of your ambari server.
  * Example: l337p455
  * Default: admin
  * Command line override: `--password`

```
$ export YAAS_SERVER_URL=http://ambari.server:8080/
$ yaas [command] [args]
```
```
$ yaas --server=http://ambari.server:8080/ [command] [args]
$ yaas --server=http://ambari.server:8080 --user=hadoop --password=elephant [command] [args]
```

> There doesn't need to be a command line parameter to override these defaults. Just use `env YAAS_USER=override yaas command ...` -- @jake-low
* If we remove these, will yaas be runnable in a pure-python environment (e.g. Docker Python base image)? @dmtucker

## blueprint

### add

```
$ yaas blueprint add ./blueprint1.json
$ cat blueprint2.json | yaas blueprint add
```

### list

```
$ yaas blueprint list
blueprint1
blueprint2
```

* Note: This will list the name of the actual Blueprint (as specified inside the JSON file) which may differ from the file name.

### rm

```
$ yaas blueprint rm blueprint1
$ yaas blueprint list
blueprint2
```

### show

```
$ yaas blueprint show blueprint2 > blueprint2.json
```

## cluster

### blueprint

```
$ yaas cluster show cluster_foo [--format=blueprint]
```

### create

```
$ yaas cluster create cluster_foo [--blueprint=blueprint2] a.example.com[:host_group] [b.example.com ...]
```

### list

```
$ yaas cluster list
cluster1
dtucker-1
dtucker-2
jlow-temp
cluster_foo
```

### rm

```
$ yaas cluster rm dtucker-2
$ yaas cluster list
cluster1
dtucker-1
jlow-temp
cluster_foo
```

### show

```
$ yaas cluster show cluster_foo
host_group_1
  a.example.com
  b.example.com
host_group_2
  c.example.com
...
```

## repo

See all configured repository URLs. Limit output by one or more of these parameters. Note that stack-version and stack-version must be specified together:
  * stack-name (e.g. HDP)
  * stack-version (e.g. 2.2)
  * os-type (e.g. redhat6)
  * repo-id (e.g. HDP-UTILS)

```
$ yaas repo
HDP 2.2
  redhat5
    HDP: http://www.example.com/redhat5/HDP
    HDP-UTILS: http://www.example.com/redhat5/HDP
  redhat6
    HDP: http://www.example.com/redhat6/HDP
    HDP-UTILS: http://www.example.com/redhat6/HDP-UTILS-1.1.0.20
  ...
$ yaas repo list --stack-name=HDP --stack-version=2.2 --repo-id=HDP
redhat5
  HDP: http://www.example.com/redhat5/HDP
redhat6
  HDP: http://www.example.com/redhat6/HDP
...
$ yaas repo list --stack-name=HDP --stack-version=2.2 --os-type=redhat6 --repo-id=HDP
http://www.example.com/redhat6/HDP
```

Specify all of the above parameters as well as "repo-url" to set the baseurl for a repository.

```
$ yaas repo --stack-name=HDP --stack-version=2.2 --os-type=redhat6 --repo-id=HDP --repo-url=http://other.example.com/redhat6/HDP
```
