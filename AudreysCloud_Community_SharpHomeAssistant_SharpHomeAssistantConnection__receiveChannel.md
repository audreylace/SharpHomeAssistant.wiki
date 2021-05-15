#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection._receiveChannel Field
Channel used to pass messages read from the websocket connection to receivers with backpressure.  
```csharp
private Channel<MemoryStream> _receiveChannel;
```
#### Field Value
[System.Threading.Channels.Channel&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Channels.Channel-1 'System.Threading.Channels.Channel`1')[System.IO.MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.MemoryStream 'System.IO.MemoryStream')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Channels.Channel-1 'System.Threading.Channels.Channel`1')
### Remarks
This will be null until the connection has been established 
