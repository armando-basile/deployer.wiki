_This page is a draft. It requires improvements_
# Package structure

* [zip file](#zip-file-structure) with upgrade files and instructions for upgrade
* hash with sha512 of zip file

<br />

## Zip file structure
* [xml file with package infos and actions list](#xml-actions-list)
* [xml file with distribution list](#xml-distributions-list)
* [folder with upgrade files](#upgrade-files)

example:
```
package.xml
distribution.xml
package-files
--> file1
--> file2
--> subfolder1
-----> file3
--> ...
```
<br />

### xml actions list
**package.xml** file contains some package information and also action list for update.
Mandatory information are:
* package name
```xml
    <package-name value="Foo" />
```
* package version
```xml
    <package-version value="1.0.0" />
```
* author
```xml
    <author value="Armando Basile" />
```
* package datetime _using format yyyy-MM-dd HH:mm:ss_
```xml
    <package-datetime value="2016-08-15 10:10:00" />
```

<br />

### xml distributions list
**distribution.xml** file contains distribution list for upgrade package. Can be used 
* client PC name
```xml
    <item item_type="name" item_value="pc1_name" />
    <item item_type="name" item_value="pc2_name" />
```

* group name (that identifies more client PC)
```xml
    <item item_type="group" item_value="group_name" />
```

* all
```xml
    <item item_type="all" item_value="" />
```

should be possible also to combine more choices:
```xml
    <item item_type="name" item_value="pc1_name" />
    <item item_type="name" item_value="pc2_name" />
    <item item_type="group" item_value="group_name" />
```

<br />

### upgrade files
package should contain a folder _"package-files"_ with all required files for upgrade




