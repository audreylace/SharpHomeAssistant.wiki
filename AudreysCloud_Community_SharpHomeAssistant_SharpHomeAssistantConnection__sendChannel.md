#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection._sendChannel Field
Channel used to pass messages to write from consumers to the websocket connection with backpressure.  
```csharp
private Channel<byte[]> _sendChannel;
```
#### Field Value
[System.Threading.Channels.Channel&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Channels.Channel-1 'System.Threading.Channels.Channel`1')[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Channels.Channel-1 'System.Threading.Channels.Channel`1')
### Remarks
This will be null until the connection has been established 
