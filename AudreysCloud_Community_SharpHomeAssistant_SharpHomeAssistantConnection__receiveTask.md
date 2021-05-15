#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection._receiveTask Field
Running receive task. Places messages on the write channel sent from the remote HA instance over the websocket.  
```csharp
private Task _receiveTask;
```
#### Field Value
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')
### Remarks
Messages are sent over this channel via the DoReceiveAync method. 
