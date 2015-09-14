Design by example

## Version

```
$ yaas version
yaas version 0.0.1
^I think this should be yaas --version, the canonical thing for unix programs.
```

## Top level commands
All require setting the YAAS_AMBARI_SERVER environment variable with the url of your ambari server, or passing in "--server" to any command.
```
$ export YAAS_AMBARI_SERVER=http://ambari.server:8080/
$ yaas [command] [args]
```
```
$ yaas --server=http://ambari.server:8080/ [command] [args]
```

### Blueprint

```
$ yaas blueprint add ./blueprint1.json
$ cat blueprint2.json | yaas blueprint add
$ yaas blueprint list
blueprint1
blueprint2
$ yass blueprint rm blueprint1
$ yaas blueprint list
blueprint2
```
* Note: `yaas blueprint list` should list the name of the actual Blueprint (as specified inside the JSON file) which may differ from the file name.

### Cluster

```
$ yaas cluster list
cluster1
dtucker-1
dtucker-2
jlow-temp
```

```
$ yaas cluster create <args?>
<?>
```

### Repository
* view: See all configured repository URLs. Limit output by one or more of these parameters. Note that stack-version and stack-version must be specified together:
  * stack-version (e.g. HDP)
  * stack-version (e.g. 2.2)
  * os-type (e.g. redhat6)
  * repo-id (e.g. HDP-UTILS)
* set: Specify all of the above parameters as well as "repo-url" to set the baseurl for a repository.
```
$ yaas repositories view
HDP 2.2
  redhat5
    HDP: http://your.mirror.com/redhat5/HDP
    HDP-UTILS: http://your.mirror.com/redhat5/HDP
  redhat6
    HDP: http://your.mirror.com/redhat6/HDP
    HDP-UTILS: http://your.mirror.com/redhat6/HDP-UTILS-1.1.0.20
  ...
```

```
$ yaas repositories view --stack-version=HDP --version=2.2 --repo-id=HDP
redhat5
  HDP: http://your.mirror.com/redhat5/HDP
redhat6
  HDP: http://your.mirror.com/redhat6/HDP
...
```

```
$ yaas repositories view --stack-version=HDP --stack-version=2.2 --os-type=redhat6 --repo-id=HDP
http://your.mirror.com/redhat6/HDP
```

```
$ yaas repositories set --stack-version=HDP --stack-version=2.2 --os-type=redhat6 --repo-id=HDP --repo-url=http://your.other.mirror/redhat6/HDP
```