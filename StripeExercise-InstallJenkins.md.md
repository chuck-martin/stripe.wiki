# Install Jenkins (Basic, Non-Production)

This topic describes how to install a clean, non-production, stand-alone instance of Jenkins.

- To upgrade a non-production instance, see [Upgrading Jenkins](https://jenkins.io/doc/book/getting-started/upgrading/).
- Staging or production instances require additional installation and configuration steps, which are described in [Advanced Jenkins Installation](https://jenkins.io/doc/book/appendix/advanced-installation/).
- A stand-alone instance uses the built-in web server (Jetty). Jenkins can also run as one server in an existing framework, such as Tomcat or Glassfish. See [Advanced Jenkins Installation](https://jenkins.io/doc/book/appendix/advanced-installation/) for details.

Jenkins can be installed on the following systems:
 - UNIX/Linux (Debian/Ubuntu, OpenIndiana Hipster, and Solaris/OmniOS/SmartOS/similar)
 - macOS
 - Windows
 - Docker

For installation on other systems, see [Advanced Jenkins Installation](https://jenkins.io/doc/book/appendix/advanced-installation/).
## System Requirements
||Minimum|Recommended for Small Teams|
|---|---|---|
|Java Version|8 (JRE or JDK)|8|
|Memory (RAM)|256MB|1GB|
|Disk Space|1GB|50GB|

For additional details, see [Discussion of hardware recommendations](https://jenkins.io/doc/book/hardware-recommendations/).

## UNIX/Linux

The procedure for installing Jenkins on a UNIX/Linux server depend on the flavor of UNIX/Linux:
- Debian/Ubuntu
- OpenIndiana Hipster
- Solaris/OmniOS/SmartOS/similar

### Debian/Ubuntu
Use `apt` to install Jenkins on Debian-based Linux distributions, such as Ubuntu.
1. Get a Jenkins package from an apt repository.
    - [Recent version](https://pkg.jenkins.io/debian/)
    - [Older, stable LTS versions](https://pkg.jenkins.io/debian-stable/)
2. Enter the following commands:
```
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```

This package installation will:

- Set up Jenkins as a daemon launched on start. See `/etc/init.d/jenkins` for more details.
- Create a `jenkins` user to run this service.
- Direct console log output to the file `/var/log/jenkins/jenkins.log`. Check this file if you are troubleshooting Jenkins.
- Populate `/etc/default/jenkins` with configuration parameters for the launch, such as `JENKINS_HOME`.
- Set Jenkins to listen on port 8080. Access this port with your browser to start configuration.
  - If your `/etc/init.d/jenkins` file fails to start Jenkins, edit `/etc/default/jenkins` and replace `8080` in the line `----HTTP_PORT=8080----` with any available port value.

### OpenIndiana Hipster

Jenkins can be installed in either the local or global zone using the [Image Packaging System](https://en.wikipedia.org/wiki/Image_Packaging_System) (IPS).

>**Disclaimer:** This platform is NOT officially supported by the Jenkins team. Use it at your own risk. Packaging and integration described in this section is maintained by the OpenIndiana Hipster team, which bundles the generic `jenkins.war` to work in that operating environment.

1. Enter the following commands:
```
pkg install jenkins
svcadm enable jenkins
```

This package installation will:

- Create a `jenkins` user to run the service and to own the directory structures under `/var/lib/jenkins`.
- Pull the OpenJDK8 and other packages required to execute Jenkins, including the `jenkins-core-weekly` package with the latest `jenkins.war`.
    - Long-Term Support (LTS) Jenkins releases currently do not support OpenZFS-based systems, so no packaging is provided at this time.
- Set up Jenkins as an SMF service instance (`svc:/network/http:jenkins`) which  can then be enabled with the `svcadm` command as used above.
- Set up Jenkins to listen on port 8080.
- Configure the log output to be managed by SMF at `/var/svc/log/network-http:jenkins.log`.


