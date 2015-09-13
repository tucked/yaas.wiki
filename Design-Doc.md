Design by example

### Version

```
$ yaas version
yaas version 0.0.1
^I think this should be yaas --version, the canonical thing for unix programs.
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