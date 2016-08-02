# Multi-platform deployer environment
![](https://github.com/armando-basile/deployer/raw/wiki/Deployer-diagram.png)

## Environment description
System was designed to manage deployment process for software upgrades in an environment with specific characteristics:
* there are many client PC
* dependencies management isn't required
* upgrade package should be simple to create 
* actions upgrades are: copy files, update xml, changes file system permissions. Complex actions aren't allowed
* Roll-back feature is enabled only for last upgraded package
