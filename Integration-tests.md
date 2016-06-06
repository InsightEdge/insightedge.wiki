# Prerequisites

We use Docker to run InsightEdge in the container. 

1. Install Docker [https://docs.docker.com/engine/installation](https://docs.docker.com/engine/installation/). For Amazon Linux instances see [this doc](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html#install_docker).
2. Configure docker daemon to listen TCP port `http://localhost:2375`, by default it listens UNIX socket. See docs [here](https://docs.docker.com/engine/quickstart/). We need TCP since [overcast library](https://github.com/xebialabs/overcast) we use works with TCP only. Example of command `docker daemon -H tcp://127.0.0.1:2375 -H unix:///var/run/docker.sock`
3. Add your user to `docker` group, so you can run `docker run hello-world` without `sudo`, see details [here](https://docs.docker.com/engine/installation/linux/ubuntulinux/#create-a-docker-group)

# Run tests

To run integration tests you have to build zip distribution first. Then run integration tests:

```bash
mvn -pl insightedge-integration-tests -P run-integration-tests clean verify
```

To only build an image and skip tests:

```bash
mvn -pl insightedge-integration-tests -P run-integration-tests -DskipTests clean verify
```

To run a single test, eg `com.gigaspaces.spark.cluster.ClusterInstallationSpec`:

```bash
mvn -pl insightedge-integration-tests -P run-integration-tests -DwildcardSuites=com.gigaspaces.spark.cluster.ClusterInstallationSpec clean verify 
```
# Zeppelin Rest API

* [Notebook rest API](https://zeppelin.incubator.apache.org/docs/0.5.6-incubating/rest-api/rest-notebook.html)
* [Interpreter rest API](https://zeppelin.incubator.apache.org/docs/0.5.6-incubating/rest-api/rest-interpreter.html)