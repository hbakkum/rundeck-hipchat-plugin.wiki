## Rundeck HipChat Plugin 1.3.0 Release
### Rundeck Version Compatibility
2.0.0+

### ChangeLog
**New Features**
+ Support for optionally specifying a custom Freemarker template for generating the HipChat message content

**Bug Fixes**

### Known Issues

### Upgrade Instructions


## Rundeck HipChat Plugin 1.2.0 Release
### Rundeck Version Compatibility
1.5.3+

### ChangeLog
**New Features**
+ First release - Sends rundeck notification messages to a HipChat room 

**Bug Fixes**

### Upgrade Instructions
First release, see installation instructions.

### Known Issues
Pre Rundeck 2.0 notification plugins only support "Instance" scoped configuration properties which means HipChat API token and room configuration must be entered in the gui each time you configure a notification (as opposed to specifying these once in a project property file).
