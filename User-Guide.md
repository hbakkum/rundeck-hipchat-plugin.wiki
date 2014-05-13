## Plugin Configuration Options
**Name:** room   
**Description:** HipChat room to send notification message to   
**Required:** True   
**Specified:** Job configuration page in GUI
***

  
**Name:** apiAuthToken   
**Description:** HipChat API authentication token. Notification level token will do.   
**Required:** True  
**Specified:**  
_Plugin version 1.1.0_   
Job configuration page in GUI
     
_Plugin version 1.2.0_   
In either your framework or project property file. 
    
**configure framework:**  
`framework.plugin.Notification.HipChatNotification.apiAuthToken=value`
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.apiAuthToken=value`
  
  
***

**Name:** messageTemplateLocation (Plugin Version 1.2.0+ only)  
**Description:** Absolute path to a FreeMarker template that will be used to generate the notification message. If unspecified a default message template will be used.   
**Required:** False  
**Specified:**    
In either your framework or project property file. 
    
**configure framework:**  
`framework.plugin.Notification.HipChatNotification.messageTemplateLocation=value`
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.messageTemplateLocation=value`

## Custom Message Template (Plugin Version 1.2.0+ only)
A custom message template can be specified (see above plugin property, _messageTemplateLocation_) which will overwrite the default template that is bundled with the plugin.