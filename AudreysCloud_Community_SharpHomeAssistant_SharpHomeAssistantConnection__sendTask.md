#### [SharpHomeAssistant](index 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection._sendTask Field
Running send task. Consumes messages off of the write channel and sends them to the remote HA instance over the websocket.  
```csharp
private Task _sendTask;
```
#### Field Value
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')
### Remarks
Messages are sent over this channel via the DoSendAsync method. 
