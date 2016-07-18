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
> Important! Do not install Jenkins into path that contains spaces

Operating Jenkins service:
```bash
sudo service jenkins start
sudo chkconfig jenkins on

sudo service jenkins restart
sudo service jenkins stop
```

## Set up environment

InsightEdge projects require next tools:
- Git: `install manually, append to PATH`
- JDK 1.8: <kbd>Manage Jenkins</kbd> > <kbd>Configure System</kbd> > <kbd>JDK</kbd>
- Maven 3.3.9: <kbd>Manage Jenkins</kbd> > <kbd>Configure System</kbd> > <kbd>Maven</kbd>, use `maven-3.3.9` as a name
- Scala 2.10.6: `install manually`, we will add environment variable for it below
- SBT 0.13.11: `install manually`, we will add it as a tool below

And next environment variables:

Name         | Description / Example
------------ | -------------------------------------------------------------------------------------
SCALA_HOME   | Scala 2.10.6 install folder                      <br/>`/home/user/scala/scala-2.10.6`
XAP_DIST     | Full path to XAP 10.2.0-ga `.zip`                <br/>`/home/user/xap/gigaspaces-xap-premium-10.2.0-ga.zip`
SPARK_DIST   | Full path to Spark 1.6.0 `.tgz`                  <br/>`/home/user/spark/spark-1.6.0-bin-hadoop2.6.tgz`

> Future XAP versions have next name: `XAP{version}_{edition}_DIST`

> For example, `XAP12_COMMUNITY_DIST` and `XAP12_PREMIUM_DIST`

## Install pipeline and utility plugins

Install next plugins via <kbd>Manage Jenkins</kbd> > <kbd>Manage Plugins</kbd> > <kbd>Available (tab)</kbd> > <kbd>Filter "{plugin name}"</kbd> > <kbd>Install</kbd>:
- Git Plugin [wiki](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
- Pipeline [wiki](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Plugin)
- Credentials Binding Plugin [wiki](https://wiki.jenkins-ci.org/display/JENKINS/Credentials+Plugin)
- GitHub Organization Folder Plugin [wiki](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Organization+Folder+Plugin)
- Custom Tools Plugin [wiki](https://wiki.jenkins-ci.org/display/JENKINS/Custom+Tools+Plugin)

## Create credentials

Generate [GitHub access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) with all permissions under `repo`.

At Jenkins <kbd>Credentials</kbd> > <kbd>Global</kbd> > <kbd>Add Credentials</kbd> > <kbd>Advanced</kbd> create `insightedge-dev` (use strictly this ID), enter token as a password.

## A bit more environment

With `Custom Tools Plugin` you can hook SBT as a custom build tool.

At <kbd>Manage Jenkins</kbd> > <kbd>Configure System</kbd> > <kbd>Custom Tool</kbd> add `sbt-0.13.11`, specify `Installation directory` without `/bin`, e.g., `/home/user/sbt-0.13.11`.

## Install and run Docker

You can find details on Docker installation here: [Integration tests](https://github.com/InsightEdge/insightedge/wiki/Integration-tests).

Here is a trace of commands to set up and run Docker on AWS Linux instance:
```bash
sudo yum install -y docker

# allow user to call docker commands without sudo, relogin to update permissions
sudo usermod -a -G docker ec2-user
exit

# append "-H tcp://127.0.0.1:2375 -H unix:///var/run/docker.sock" to OPTIONS, used by maven plugin
sudo vi /etc/sysconfig/docker

# start and test docker
sudo service docker start
docker info

# allow jenkins to use docker
sudo usermod -a -G docker jenkins
sudo service jenkins stop
sudo service jenkins start

# create /download directory for temp project artifacts
sudo mkdir /download
sudo chmod 777 /download
sudo chmod a+rwx /download
```

## Create a project for InsightEdge

Now everything should be ready to build all InsightEdge projects with one configuration.

At Jenkins <kbd>New Item</kbd> > <kbd>GitHub Organization</kbd>:
- put `insightedge` at `Item name`, click `OK`
- in `Project Sources` choose credentials, make sure `Owner` is `insightedge`
- in `Advanced` put `refs/pull/*` into `Exclude branches`
- in `Build triggers` enable `Build periodically` with `H/5 * * * *` cron

> Important! Do not use spaces in project name

When you build the project now, it should find a bunch of InsightEdge repositories (maybe with additional branches) and start building them. Optionally, you can simplify the view: at <kbd>insightedge</kbd> > <kbd>Edit View</kbd> tick the `Recurse in subfolders`.

## Cheatsheet

```bash
# interactive bash as jenkins
sudo su -s /bin/bash jenkins
# insightedge workspace
cd /var/lib/jenkins/workspace/insightedge/insightedge
# delete all docker containers
docker rm $(docker ps -a -q)
# delete all docker images
docker rmi $(docker images -a -q)
# delete all files/folder except 'master'
ls | grep -v master | xargs rm -r
# free up space / for docker https://github.com/docker/docker/issues/18867
docker ps -qa | xargs docker inspect --format='{{ .State.Pid }}' | xargs -IZ fstrim /proc/Z/root/
```

Add more space to Device Mapper's Pool: [link](https://docs.docker.com/engine/userguide/storagedriver/device-mapper-driver/#/increase-capacity-on-a-running-device) (we seem to have `loop-lvm` configuration)

> TODO: Verify when we will run out of the space, and add steps

## Cron
We free up the space every week with cron:
```bash
sudo crontab -l
```
```
5 8 * * 7 /home/ec2-user/space_cleanup.sh
```

## Jenkins In-process Script Approval
Jenkins -> Manage Jenkins -> In-process Script Approval
Added approval for string.equalsIgnoreCase(otherString) method