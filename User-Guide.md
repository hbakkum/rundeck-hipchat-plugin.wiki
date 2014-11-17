## Plugin Configuration Options
**Name:** room   
**Description:** HipChat room to send notification message to   
**Required:** True   
**Configured In:** Job configuration page in GUI  
**Since:** 1.0.0   
***

**Name:** apiAuthToken    
**Description:** HipChat API authentication token. Notification level token will do.    
**Required:** True  
**Configured In:** 
**Since:** 1.0.0   
_Plugin version 1.0.0_   
Job configuration page in GUI
     
_Plugin version 1.2.0+_   
In either your framework or project property file. 
    
**configure framework:**  
`framework.plugin.Notification.HipChatNotification.apiAuthToken=value`
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.apiAuthToken=value`
  

***


**Name:** apiVersion   
**Description:** HipChat API version to use  
**Required:** False (defaules to v1)    
**Configured In:**  
**Since:** 1.3.0  
**Configured In:**   
In either your framework or project property file.   
 
**configure framework:**    
`framework.plugin.Notification.HipChatNotification.apiVersion=value`  
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.apiVersion=value`  
   
***

**Name:** messageTemplateLocation 
**Description:** Absolute path to a FreeMarker template that will be used to generate the notification message. If unspecified a default message template will be used.   
**Required:** False  
**Since:** 1.2.0  
**Configured In:**    
In either your framework or project property file. 
    
**configure framework:**  
`framework.plugin.Notification.HipChatNotification.messageTemplateLocation=value`
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.messageTemplateLocation=value`

## Custom Message Template 
(Plugin Version 1.2.0+ only)   
A custom message template can be specified (see above plugin property, _messageTemplateLocation_) which will overwrite the default template that is bundled with the plugin. The template must be written using the [FreeMarker](http://freemarker.org/) template language. The following model will be available in the template:

+ All execution data attributes listed [here](http://rundeck.org/2.1.1/developer/notification-plugin.html#execution-data)
+ _trigger_ - the name of the trigger event that caused the notification; value will be one of, start|failure|success 