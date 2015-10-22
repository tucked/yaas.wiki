# Feature Proposals

# `ambari-client` Parity

https://github.com/apache/ambari/tree/trunk/ambari-client/python-client/src/main/python/ambari_client

## Ambari Shell Parity

Remaining:
* host components - Lists the components assigned to the selected host
* service components - Lists all services with their components
* service list - Lists the available services
* services start - Starts all the services
* services stop - Stops all the running services
* tasks - Lists the Ambari tasks

# yaas

Implement in Python 2 with interoperability with Python 3 in mind.
* Use `from __future__ import absolute_import` before any imports.
* Use `from __future__ import print_function` and `print()` instead of `print`.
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
(full JSON response)
```

# Server API Commands

All API commands require setting these environment variables or specifying them to any command:
* `YAAS_SCHEME`--the scheme to use when connecting to ambari
  * Example: https
  * Default: http
* `YAAS_SERVER`--the address or name of your ambari server
  * Example: ambari.example.com
  * Default: *none* (This is required.)
* `YAAS_PORT`--the port of your ambari server
  * Example: 443
  * Default: 8080
* `YAAS_USER`--the user to auth with your ambari server
  * Example: l337u53r
  * Default: admin
* `YAAS_PASSWORD`--the url of your ambari server
  * Example: l337p455
  * Default: admin

```
$ export YAAS_SERVER=ambari.example.com
$ env YAAS_USER=foo yaas ...
```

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

### remove

```
$ yaas blueprint remove blueprint1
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

### destroy

```
$ yaas cluster destroy dtucker-2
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

## host

### list

```
$ yaas host list
a.example.com
b.example.com
c.example.com
```

## repo

### list

See all configured repository URLs. Limit output by one or more of these parameters. Note that stack-version and stack-version must be specified together:
  * stack-name (e.g. HDP)
  * stack-version (e.g. 2.2)
  * os-type (e.g. redhat6)
  * repo-name (e.g. HDP-UTILS)

```
$ yaas repo list
HDP-2.2
  redhat5
    HDP: http://www.example.com/redhat5/HDP
    HDP-UTILS: http://www.example.com/redhat5/HDP
  redhat6
    HDP: http://www.example.com/redhat6/HDP
    HDP-UTILS: http://www.example.com/redhat6/HDP-UTILS-1.1.0.20
  ...
$ yaas repo list --stack-name=HDP --stack-version=2.2 --repo-name=HDP-UTILS
redhat5
  HDP: http://www.example.com/redhat5/HDP-UTILS
redhat6
  HDP: http://www.example.com/redhat6/HDP-UTILS
...
$ yaas repo list --stack-name=HDP --stack-version=2.2 --os-type=redhat6 --repo-name=HDP
http://www.example.com/redhat6/HDP
```

### set

```
$ yaas repo set [--verify-baseurls=true] repo-changed.json
```

### add

```
$ yaas repo add [--verify-baseurls=true] repo.json
```

### remove

```
$ yaas repo remove HDP 2.2
```