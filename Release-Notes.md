## Rundeck HipChat Plugin 1.3.0 Release
### Rundeck Version Compatibility
2.0.0+

### ChangeLog
**New Features**
+ Support for optionally specifying a custom Freemarker template for generating the HipChat message content

**Improvements**
+ API Auth Token plugin property scope changed from 'unspecified' to 'project' allowing token to be defined once only in framework or project property file

**Bug Fixes**

### Known Issues
+ https://github.com/hbakkum/rundeck-hipchat-plugin/issues/2

### Upgrade Instructions


***

## Rundeck HipChat Plugin 1.2.0 Release
### Rundeck Version Compatibility
1.5.3+

### ChangeLog
**New Features**
+ First release - Sends rundeck notification messages to a HipChat room 

**Improvements**

**Bug Fixes**

### Upgrade Instructions
First release, see [installation instructions](https://github.com/hbakkum/rundeck-hipchat-plugin#installation-instructions).

### Known Issues
+ Pre Rundeck 2.0 notification plugins only support "Instance" scoped configuration properties which means HipChat API token and room configuration must be entered in the gui each time you configure a notification (as opposed to specifying these once in a project property file).
