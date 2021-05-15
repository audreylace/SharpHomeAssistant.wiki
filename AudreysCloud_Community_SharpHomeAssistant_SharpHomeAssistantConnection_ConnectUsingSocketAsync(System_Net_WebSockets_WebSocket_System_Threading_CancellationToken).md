#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection.ConnectUsingSocketAsync(WebSocket, CancellationToken) Method
This method should be used if you already have an open active websocket connection to a Home  
Assistant instance but have not yet completed the authentication phase.  
  
https://developers.home-assistant.io/docs/api/websocket/#authentication-phase  
  
```csharp
public System.Threading.Tasks.Task ConnectUsingSocketAsync(System.Net.WebSockets.WebSocket socket, System.Threading.CancellationToken cancellationToken);
```
#### Parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectUsingSocketAsync(System_Net_WebSockets_WebSocket_System_Threading_CancellationToken)_socket'></a>
`socket` [System.Net.WebSockets.WebSocket](https://docs.microsoft.com/en-us/dotnet/api/System.Net.WebSockets.WebSocket 'System.Net.WebSockets.WebSocket')  
The socket to use. This socket should be in the Open state. Once passed in this socket should no longer be used by consuming code.
  
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectUsingSocketAsync(System_Net_WebSockets_WebSocket_System_Threading_CancellationToken)_cancellationToken'></a>
`cancellationToken` [System.Threading.CancellationToken](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.CancellationToken 'System.Threading.CancellationToken')  
Token used to cancel the async operation.
  
#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
The task representing the async operation.
#### Exceptions
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Throws an invalid operation exception if the web socket is not in the open state.
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Throws an invalid operation excepption if this class is not in the NotConnected state.
[ConnectFailedException](AudreysCloud_Community_SharpHomeAssistant_Exceptions_ConnectFailedException.md 'AudreysCloud.Community.SharpHomeAssistant.Exceptions.ConnectFailedException')  
Thrown when the remote server rejects the authentication message.
[SharpHomeAssistantProtocolException](AudreysCloud_Community_SharpHomeAssistant_Exceptions_SharpHomeAssistantProtocolException.md 'AudreysCloud.Community.SharpHomeAssistant.Exceptions.SharpHomeAssistantProtocolException')  
Thrown if some sort of internal error occurs during the authentication handshake.
[System.OperationCanceledException](https://docs.microsoft.com/en-us/dotnet/api/System.OperationCanceledException 'System.OperationCanceledException')  
If the source of the cancellation token is cancelled.
### Remarks
Cancelling this operation can put this class in the aborted state. Check before trying to use this class again if a connect operation is cancelled.
