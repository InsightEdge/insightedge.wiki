## Introduction

This wiki will guide you through the Jenkins setup and configuration required for InsightEdge projects.

## Install Jenkins

> Assuming you want a fixed version, not the latest one

Installing Jenkins as a service (Linux):
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat-stable/jenkins.repo
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo yum install jenkins-1.642.4-1.1
```

Operating Jenkins service:
```bash
sudo service jenkins start
sudo chkconfig jenkins on

sudo service jenkins restart
sudo service jenkins stop
```

## Set up environment

InsightEdge projects require next tools:
- JDK 1.8: `Manage Jenkins > Configure System > JDK`
- Maven 3.3.9: `Manage Jenkins > Configure System > Maven`, use `maven-3.3.9` as a name
- Scala 2.10.6: `install manually`, we will add environment variable for it below
- SBT 0.13.11: `install manually`, we will add it as a tool below

And next environment variables:

Name         | Description / Example
------------ | -------------------------------------------------------------------------------------
SCALA_HOME   | Scala 2.10.6 install folder                      <br/>`/home/user/scala/scala-2.10.6`
XAP_HOME_DIR | Path to unzipped XAP 10.2.0 with premium license <br/>`/home/user/xap/gigaspaces-xap-premium-10.2.0-ga`
XAP_DIST     | Full path to XAP 10.2.0-ga `.zip`                <br/>`/home/user/xap/gigaspaces-xap-premium-10.2.0-ga.zip`
SPARK_DIST   | Full path to Spark 1.6.0 `.tgz`                  <br/>`/home/user/spark/spark-1.6.0-bin-hadoop2.6.tgz`

## Create credentials

Generate [GitHub access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) with all permissions under `repo`.

At Jenkins `Credentials > Global > Add Credentials > Advanced` create `insightedge-dev` (use strictly this ID).

## Install pipeline and utility plugins

> TODO

## Create a project for InsightEdge

> TODO