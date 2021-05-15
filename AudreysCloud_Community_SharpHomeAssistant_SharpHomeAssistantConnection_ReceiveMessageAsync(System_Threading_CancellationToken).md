#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection.ReceiveMessageAsync(CancellationToken) Method
Receives a message from the remote Home Assistant server.  
```csharp
public System.Threading.Tasks.Task<AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase> ReceiveMessageAsync(System.Threading.CancellationToken cancellationToken);
```
#### Parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ReceiveMessageAsync(System_Threading_CancellationToken)_cancellationToken'></a>
`cancellationToken` [System.Threading.CancellationToken](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.CancellationToken 'System.Threading.CancellationToken')  
Token used to abort waiting for a message.
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[IncomingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
A task which will be populated with an incoming message once one is received from the websocket. If for some reason the receive failed, null will be returned.
#### Exceptions
[System.OperationCanceledException](https://docs.microsoft.com/en-us/dotnet/api/System.OperationCanceledException 'System.OperationCanceledException')  
If this receive operation was cancelled by the   
passed in cancellation token then the exception's token will equal that.  
If the token does not match the passed in one, that means that any of the internal cancellation souces have been cancelled. This   
can happen for many reasons from consuming API calling CloseAsync to the remote connection sending a request close message.  
