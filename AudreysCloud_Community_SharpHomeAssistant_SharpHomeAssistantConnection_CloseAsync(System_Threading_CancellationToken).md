#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection.CloseAsync(CancellationToken) Method
Closes down the connection gracefully.  
```csharp
public System.Threading.Tasks.Task CloseAsync(System.Threading.CancellationToken cancellationToken);
```
#### Parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_CloseAsync(System_Threading_CancellationToken)_cancellationToken'></a>
`cancellationToken` [System.Threading.CancellationToken](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.CancellationToken 'System.Threading.CancellationToken')  
Used to cancel the graceful operation. This is equivalent to calling Abort.
  
#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
Task representing the asyncronous operation.
#### Exceptions
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Throws an invalid operation exception if this class is not in the Connected state.
### Remarks
Exceptions that occured in any internal task will bubble up through this method since all background operations are joined here.
