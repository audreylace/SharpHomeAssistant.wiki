#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection._socket Field
The websocket that is used to connect to the Home Assistant instance.
```csharp
private WebSocket _socket;
```
#### Field Value
[System.Net.WebSockets.WebSocket](https://docs.microsoft.com/en-us/dotnet/api/System.Net.WebSockets.WebSocket 'System.Net.WebSockets.WebSocket')
### Remarks
This will be null until the connection has been established.
