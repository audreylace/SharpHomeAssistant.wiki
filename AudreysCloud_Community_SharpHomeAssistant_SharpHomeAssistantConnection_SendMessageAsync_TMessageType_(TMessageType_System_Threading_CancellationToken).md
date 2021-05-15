#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection.SendMessageAsync&lt;TMessageType&gt;(TMessageType, CancellationToken) Method
Sends a message to the Home Assistant server.  
```csharp
public System.Threading.Tasks.Task<bool> SendMessageAsync<TMessageType>(TMessageType message, System.Threading.CancellationToken cancellationToken)
    where TMessageType : AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase;
```
#### Type parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SendMessageAsync_TMessageType_(TMessageType_System_Threading_CancellationToken)_TMessageType'></a>
`TMessageType`  
Type of the message being passed in. This must derive from OutgoingMessageBase.
  
#### Parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SendMessageAsync_TMessageType_(TMessageType_System_Threading_CancellationToken)_message'></a>
`message` [TMessageType](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SendMessageAsync_TMessageType_(TMessageType_System_Threading_CancellationToken).md#AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SendMessageAsync_TMessageType_(TMessageType_System_Threading_CancellationToken)_TMessageType 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.SendMessageAsync&lt;TMessageType&gt;(TMessageType, System.Threading.CancellationToken).TMessageType')  
Message to send.
  
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SendMessageAsync_TMessageType_(TMessageType_System_Threading_CancellationToken)_cancellationToken'></a>
`cancellationToken` [System.Threading.CancellationToken](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.CancellationToken 'System.Threading.CancellationToken')  
Token used to abort this send.
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
The task representing the async send operation. True if the message was queued to be sent, false otherwise.
#### Exceptions
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Throws an invalid operation exception if this class is not in the Connected state.
[System.OperationCanceledException](https://docs.microsoft.com/en-us/dotnet/api/System.OperationCanceledException 'System.OperationCanceledException')  
If this send operation was cancelled by the   
passed in cancellation token then the exception's token will equal that.  
If the token does not match the passed in one, that means that any of the internal cancellation souces have been cancelled. This   
can happen for many reasons from consuming API calling CloseAsync to the remote connection sending a request close message.  
[SharpHomeAssistantProtocolException](AudreysCloud_Community_SharpHomeAssistant_Exceptions_SharpHomeAssistantProtocolException.md 'AudreysCloud.Community.SharpHomeAssistant.Exceptions.SharpHomeAssistantProtocolException')  
Thrown if for some reason the message can not be serialized into JSON
