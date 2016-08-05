# Multi-platform deployer environment
![](https://github.com/armando-basile/deployer/raw/wiki/Deployer-diagram.png)

## Environment description
System was designed to manage deployment process for software upgrades in an environment with specific characteristics:
* there are many client pc
* dependencies management isn't required
* upgrade package should be simple to create 
* actions upgrades are: copy files, update xml, changes file system permissions. Complex actions aren't allowed
* rollback feature is enabled only for last upgraded package

## Targets
* cross platform - client side component should be available for archs x86, x86-x64, ARM and for OS Linux, MS Windows
* Trace installations _(package release number, install date, machine ...)_ 
* Reduce human contribution for installation steps

## Components
* [[Service on Deployer Server|Deployer-Engine]] to parse and prepare incoming packages for deploying
* [[Dispatcher on Deployer Server|Dispatcher]] to manage interaction with client PC for upgrades
* [[Desktop application|Deployer-Client]] to manage user interface and upgrade process on client PC
* [[Web application|Deployer-Maintenance-Webapp]] for maintenance, report and audit activities
