#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection.ConnectAsync(Uri, CancellationToken) Method
This method opens a websocket connection to the Home Assistant server at the provided uri and does the authentication handshake.  
```csharp
public System.Threading.Tasks.Task ConnectAsync(System.Uri serverUri, System.Threading.CancellationToken cancellationToken);
```
#### Parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectAsync(System_Uri_System_Threading_CancellationToken)_serverUri'></a>
`serverUri` [System.Uri](https://docs.microsoft.com/en-us/dotnet/api/System.Uri 'System.Uri')  
URI of the server to connect to.
  
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectAsync(System_Uri_System_Threading_CancellationToken)_cancellationToken'></a>
`cancellationToken` [System.Threading.CancellationToken](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.CancellationToken 'System.Threading.CancellationToken')  
  
#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
The task representing the async operation.
#### Exceptions
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Throws an invalid operation excepption if this class is not in the NotConnected state.
[ConnectFailedException](AudreysCloud_Community_SharpHomeAssistant_Exceptions_ConnectFailedException.md 'AudreysCloud.Community.SharpHomeAssistant.Exceptions.ConnectFailedException')  
Thrown when the remote server rejects the authentication message or a websocket failure is encountered during the connect attempt.
[SharpHomeAssistantProtocolException](AudreysCloud_Community_SharpHomeAssistant_Exceptions_SharpHomeAssistantProtocolException.md 'AudreysCloud.Community.SharpHomeAssistant.Exceptions.SharpHomeAssistantProtocolException')  
Thrown if some sort of internal error occurs during the authentication handshake.
[System.OperationCanceledException](https://docs.microsoft.com/en-us/dotnet/api/System.OperationCanceledException 'System.OperationCanceledException')  
If the source of the cancellation token is cancelled.
