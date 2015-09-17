Design by example

# ambari-shell commands
`ambari-shell` supports these (struck items are documented below or rejected):
* ~~blueprint add - Add a new blueprint with either --url or --file~~
  * **accepted**
* ~~blueprint defaults - Adds the default blueprints to Ambari~~
  * **rejected (non-standard)**
* ~~blueprint list - Lists all known blueprints~~
  * **accepted**
* ~~blueprint show - Shows the blueprint by its id~~
  * **rejected (Use `cat`.)**
* ~~cluster assign - Assign host to host group~~
  * **accepted as `cluster create`**
* ~~cluster autoAssign - Auto assigns host to host groups (based on blueprint cardinality)~~
  * **accepted as `cluster create`**
* ~~cluster build - Starts to build a cluster~~
  * **accepted as `cluster create`**
* ~~cluster create - Create a cluster based on current blueprint and assigned hosts~~
  * **accepted**
* ~~cluster delete - Delete the cluster~~
  * **accepted as `cluster rm`**
* ~~cluster preview - Shows the currently assigned hosts~~
  * **rejected (n/a in stateless design)**
* ~~cluster reset - Clears the host - host group assignments~~
  * **rejected (n/a in stateless design)**
* ~~debug off - Stops showing the URL of the API calls~~
  * **rejected (n/a in stateless design)**
* debug on - Shows the URL of the API calls
  * [DISCUSS] Do we want `--verbose` to do this? -dtucker
    * +1 on --verbose
* ~~exit - Exits the shell~~
  * **rejected (n/a in stateless design)**
* ~~hello - Prints a simple elephant to the console~~
  * **accepted**
* ~~help - List all commands usage~~
  * **accepted**
* ~~hint - Shows some hints~~
  * **rejected (n/a in stateless design)**
* host components - Lists the components assigned to the selected host
* ~~host focus - Sets the useHost to the specified host~~
  * **rejected (n/a in stateless design)**
* host list - Lists the available hosts
* ~~quit - Exits the shell~~
  * **rejected (n/a in stateless design)**
* ~~script - Parses the specified resource file and executes its commands~~
  * **rejected (n/a in stateless design)**
* service components - Lists all services with their components
* service list - Lists the available services
* services start - Starts all the services
* services stop - Stops all the running services
* tasks - Lists the Ambari tasks
* ~~version - Displays shell version~~
  * **accepted**

* [DISCUSS] Do we want finer grained control over services and tasks? i.e. start/stop/view status of services, and start, cancel, and view status of tasks? -karth295
# yaas

## help
```
$ yaas help
...
$ yaas --help
...
```

## version

```
$ yaas version
yaas version 0.0.1 ([DISCUSS] add license/author/etc. info?)
$ yaas --version
0.0.1
```
* [DISCUSS] These 2 options are not mutually exclusive. Let's have both! I also vote to make one machine-parseable.
  * These seems like overkill to me for such a small project. Why do you want something that's "machine" parsable. I can make a pull request--argparse has "version" as an action -karthik
    * My thinking is: I never know which of these to use haha... `--version` and `--help` seem to be UNIX-y and Pythonic while the `version` subparser seems to be more Hadoop-y. It's simple enough to implement, and we can have the best of both worlds. `help` falls into a similar situation. -dtucker

## hello
```
$ yaas hello
                .-.._
          __  /`     '.
       .-'  `/   (   a \
      /      (    \,_   \
     /|       '---` |\ =|
    ` \    /__.-/  /  | |
       |  / / \ \  \   \_\
       |__|_|  |_|__\
```
* Ia this really necessary? :p

# Server API Commands
All API commands require setting these environment variables or specifying them to any command:
* `YAAS_AMBARI_SERVER`--the url of your ambari server.
  * Example: http://ambari.server:8080/
    * [DISCUSS] A "server" makes me think I should put an IP or FQDN. We should either run with `YAAS_SERVER` and `YAAS_SERVER_PORT` (which defaults to 8080) or `YAAS_SERVER_URL`. -dtucker
    * I like YAAS_SERVER_URL.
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
$ export YAAS_AMBARI_SERVER=http://ambari.server:8080/
$ yaas [command] [args]
```
```
$ yaas --server=http://ambari.server:8080/ [command] [args]
$ yaas --server=http://ambari.server:8080 --user=hadoop --password=elephant [command] [args]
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

### rm
```
$ yass blueprint rm blueprint1
$ yaas blueprint list
blueprint2
```
* [DISCUSS] `ambari-shell` doesn't actually implement this. I wonder if that is because Ambari REST API doesn't support it? -dtucker
  * You can delete any resource that's an endpoint: https://github.com/apache/ambari/blob/trunk/ambari-server/docs/api/v1/index.md. Blueprints can probably be deleted. My guess is that this isn't a very common operation, so they just didn't include it.

## cluster

### create
```
$ yaas cluster create --blueprint=blueprint2 --name=cluster_foo a.example.com[:host_group] [b.example.com ...]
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

## repo

* [DISCUSS] Would `add` makes sense under `repo`? -dtucker
  * No, because you are (potentially) overriding an existing value. `set` sounds idempotent (like HTTP PUT) and `add` sounds like HTTP POST.

### list

* [DISCUSS] I vote we change this to `list` to be more consistent with `blueprint` and `cluster`. -dtucker
  * Agreed (delete when read)

See all configured repository URLs. Limit output by one or more of these parameters. Note that stack-version and stack-version must be specified together:
  * stack-version (e.g. HDP)
  * stack-version (e.g. 2.2)
  * os-type (e.g. redhat6)
  * repo-id (e.g. HDP-UTILS)
```
$ yaas repo view
HDP 2.2
  redhat5
    HDP: http://your.mirror.com/redhat5/HDP
    HDP-UTILS: http://your.mirror.com/redhat5/HDP
  redhat6
    HDP: http://your.mirror.com/redhat6/HDP
    HDP-UTILS: http://your.mirror.com/redhat6/HDP-UTILS-1.1.0.20
  ...
$ yaas repo view --stack-version=HDP --version=2.2 --repo-id=HDP
redhat5
  HDP: http://your.mirror.com/redhat5/HDP
redhat6
  HDP: http://your.mirror.com/redhat6/HDP
...
$ yaas repo view --stack-version=HDP --stack-version=2.2 --os-type=redhat6 --repo-id=HDP
http://your.mirror.com/redhat6/HDP
```

### set
Specify all of the above parameters as well as "repo-url" to set the baseurl for a repository.
```
$ yaas repo set --stack-version=HDP --stack-version=2.2 --os-type=redhat6 --repo-id=HDP --repo-url=http://your.other.mirror/redhat6/HDP
```