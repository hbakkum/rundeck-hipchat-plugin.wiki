## Plugin Configuration Options
**Name:** room   
**Description:** HipChat room name or ID (ID is recommended) to send notification message to   
**Required:** True   
**Since:** 1.0.0  
**Configured In:** Job configuration page in GUI  
(Plugin Version 1.4.0+ only)
You can specify multiple rooms by separating them with a comma. If you are using HipChat API v2 then you may need to configure an auth token per room (see below)
***

**Name:** apiAuthToken    
**Description:** HipChat API authentication token. Notification level token will do.    
**Required:** True  
**Since:** 1.0.0   
**Configured In:** 
_Plugin version 1.0.0_   
Job configuration page in GUI
     
_Plugin version 1.2.0+_   
In either your framework or project property file. 
    
**configure framework:**  
`framework.plugin.Notification.HipChatNotification.apiAuthToken=value`
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.apiAuthToken=value`
  
_Plugin version 1.4.0+_  
If you are using HipChat API v2 and sending notifications to multiple rooms you may need to create a 'room notification' token per room. When generating the token, it is recommended that you specify 'rundeck' as the label as this will appear as the username for the notification in HipChat. A room notification token can be specified using the following format:   

_${room_name_or_id}:${api_auth_token}_

e.g. **12345:TT0Xj1dPMP4rOKbza4hqP2GNEgbtv9BZWisDavy0**

Comma separate to specify tokens for multiple rooms:   
**12345:TT0Xj1dPMP4rOKbza4hqP2GNEgbtv9BZWisDavy0, 2468:P2GNEgbtv9BZWisDavy0TT0Xj1dPMP4rOKbza4hq**

If the ${room_name_or_id} component is dropped, then the token will be used as the default in the case where no token is found for a room:

**12345:TT0Xj1dPMP4rOKbza4hqP2GNEgbtv9BZWisDavy0, 2468:P2GNEgbtv9BZWisDavy0TT0Xj1dPMP4rOKbza4hq, WisDavy0TT0Xj1dPdPMP4rOKbza4hqP2GNEgbt**                                                                                                                     
^                                                                                                                default token

***
**Name:** apiAuthTokenOverride    
**Description:** Overrides any HipChat API authentication tokens used in your framework or project property files. __NOTE__: Configuring tokens at this level will likely result in token duplication and will also mean that your token will be available in clear text within the rundeck UI. Only manage your API tokens here if you are comfortable with these issues and it is impractical to manage tokens in your framework or project properties files (which is the recommended approach). See the documentation for the apiAuthToken property above for a description of the format expected when you need to notify multiple rooms.  
**Required:** False  
**Since:** 1.7.0   
**Configured In:**  
Job configuration page in GUI

***


**Name:** apiVersion   
**Description:** HipChat API version to use  
**Required:** False (defaults to v1)    
**Since:** 1.3.0  
**Configured In:**   
In either your framework or project property file.   
 
**configure framework:**    
`framework.plugin.Notification.HipChatNotification.apiVersion=value`  
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.apiVersion=value`  

  ***

**Name:** hipchatServerBaseUrl   
**Description:** If your hosting your own hipchat server, then this property allows you to specify the base URL of your hipchat server
**Required:** False    
**Since:** 1.3.0  
**Configured In:**   
In either your framework or project property file.   
 
**configure framework:**    
`framework.plugin.Notification.HipChatNotification.hipchatServerBaseUrl=https\://myhipchatserver.com`  
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.hipchatServerBaseUrl=https\://myhipchatserver.com` 

**Name:** proxyHost   
**Description:** Proxy host to use when communicating to the HipChat API  
**Required:** False     
**Since:** 1.5.0  
**Configured In:**   
In either your framework or project property file.   
 
**configure framework:**    
`framework.plugin.Notification.HipChatNotification.proxyHost=value`  
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.proxyHost=value`  
 
***

**Name:** proxyPort   
**Description:** Proxy port to use when communicating to the HipChat API  
**Required:** False    
**Since:** 1.5.0  
**Configured In:**   
In either your framework or project property file.   
 
**configure framework:**    
`framework.plugin.Notification.HipChatNotification.proxyPort=value`  
    
**configure project:**  
`project.plugin.Notification.HipChatNotification.proxyPort=value`  
 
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

+ All execution data attributes listed [here](http://rundeck.org/docs/developer/notification-plugin.html#execution-data)
+ _trigger_ - the name of the trigger event that caused the notification; value will be one of, start|failure|success 