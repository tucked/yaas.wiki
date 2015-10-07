# Feature Proposals

* host list - /api/v1/hosts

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
(request + response)
```

# Server API Commands

All API commands require setting these environment variables or specifying them to any command:
* `YAAS_SERVER_URL`--the url of your ambari server.
  * Example: http://ambari.server:8080/
  * Default: *none* (This is required.)
  * [DISCUSS]

    > I vote we switch this to `YAAS_SCHEMA`, `YAAS_SERVER`, and `YAAS_PORT` for a few reasons. (1) We can set reasonable defaults for schema and port. (2) A proper URL (like the example above) includes a path (`/`); however, it is `yaas`'s job to specify the appropriate path (`/api/v1/...`). If both do it, we get something like `http://ambari.server:8080//api/v1/...` which returns a 404. (3) If we want to be smart about handling 2, we would probably end up parsing out schema, server, and port and storing them separately anyways. If they are split from the beginning, we can save the user some typing and the developer some parsing... win-win. @dmtucker

* `YAAS_USER`--the user to auth with your ambari server.
  * Example: l337u53r
  * Default: admin
* `YAAS_PASSWORD`--the url of your ambari server.
  * Example: l337p455
  * Default: admin

```
$ export YAAS_SERVER_URL=http://ambari.server:8080/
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
$ yaas repo set [--verify-baseurls=false] repo-changed.json
```

### add

```
$ yaas repo add [--verify-baseurls=false] repo.json
```
* [DISCUSS]: What do we think about having a verify baseurls option? And should it default to true? @karth295
  * +1 - It should default to whatever Ambari defaults to. @dmtucker

### remove

```
$ yaas repo remove HDP 2.2
```