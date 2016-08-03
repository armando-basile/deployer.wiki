_This page is a draft. It requires improvements_
# Package structure

* [zip file](#zip-file-structure) with upgrade files and instructions for upgrade
* hash with sha512 of zip file


## Zip file structure
* [xml file with actions list](#xml-actions-list)
* [xml file with distribution list](#xml-distributions-list)
* [folder with upgrade files](#upgrade-files)


### xml actions list




### xml distributions list
This xml file contains distribution list for upgrade package. Can be used 
* client PC name
* group name (that identifies more client PC)
* all

example:
```xml
...
    <item item_type="name" item_value="pc_name" />
    <item item_type="group" item_value="group_name" />
    <item item_type="all" item_value="" />
...

```




### upgrade files
