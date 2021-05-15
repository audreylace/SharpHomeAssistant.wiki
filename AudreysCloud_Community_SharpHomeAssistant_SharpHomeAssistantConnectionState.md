#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant')
## SharpHomeAssistantConnectionState Enum
Enum representing the state of the sharp home assistant connection.  
```csharp
public enum SharpHomeAssistantConnectionState

```
#### Fields
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnectionState_Aborted'></a>
`Aborted` 4  
The instance closed the connection uncleanly. The instance can not be re-used in this state since  
aborting leaves various internal resources in ill defined states.  
  
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnectionState_Closing'></a>
`Closing` 3  
The connection is in the closing state. A close message has been either sent or received over  
the websocket connection. The instance is unwiding the connection and flushing all remaining messages.  
  
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnectionState_Connected'></a>
`Connected` 2  
The connection is open and messages can not be sent and received over it.  
  
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnectionState_Connecting'></a>
`Connecting` 1  
A websocket connection is open and the instance is in the process of   
authenticating.  
  
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnectionState_NotConnected'></a>
`NotConnected` 0  
No connection is open to the remote home assistant instance.  
  
