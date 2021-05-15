#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection._forceShutdown Field
Cancellation source used to stop all async operations in the class. All async operations  
should subscribe to token source. This source is cancelled when abort is called.   
Code is not expected to gracefully recover from this as once this cancellation source  
is cancelled the class is put into the abort state.  
```csharp
private CancellationTokenSource _forceShutdown;
```
#### Field Value
[System.Threading.CancellationTokenSource](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.CancellationTokenSource 'System.Threading.CancellationTokenSource')
