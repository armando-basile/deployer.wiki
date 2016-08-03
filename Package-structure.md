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

#### Mandatory information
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

#### Action list has this format:
```xml
    <actions>
        <action type="action_type" 
                param1=""
                param2=""
                ...
        />
        <action type="action_type" 
                param1=""
                param2=""
                ...
        />
    </actions>
```

<br />

#### Supported actions
* file copy from _package-files_ folder into file system on client PC
```xml
        <action type="file-copy" 
                orig="file1"
                dest="/var/project/file1"
        />
```
* folder copy (with all files and subfolders) from _package-files_ folder into file system on client PC
```xml
        <action type="folder-copy" 
                orig="subfolder1"
                dest="/var/project/subfolder1"
        />
```
* change permissions on linux os _(owner is optional)_
```xml
        <action type="set-permissions" 
                path="/var/project/subfolder1"
                owner="armando:armando"
                permissions="775"
        />
```

* change permissions on ms win os _(R=read, W=write, C=Modify, F=full control)_
```xml
        <action type="set-permissions" 
                path="c:/project/subfolder1"
                owner="armando"
                permissions="C"
        />
```
* add/update xml node attribute
```xml
        <action type="xml-update" 
                path="c:/project/subfolder1/demo.xml"
                node="/root/master"
                attribute="timeout"
                value="6000"
        />
```




<br />

### xml distributions list
**distribution.xml** file contains distribution list for upgrade package. Can be used 
* client PC name
```xml
    <item type="name" value="pc1_name" />
    <item type="name" value="pc2_name" />
```

* group name (that identifies more client PC)
```xml
    <item type="group" value="group_name" />
```

* all
```xml
    <item type="all" value="" />
```

should be possible also to combine more choices:
```xml
    <item type="name" value="pc1_name" />
    <item type="name" value="pc2_name" />
    <item type="group" value="group_name" />
```

<br />

### upgrade files
package should contain a folder _"package-files"_ with all required files for upgrade




