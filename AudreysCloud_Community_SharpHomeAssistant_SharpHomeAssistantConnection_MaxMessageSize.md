#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant').[SharpHomeAssistantConnection](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection')
## SharpHomeAssistantConnection.MaxMessageSize Property
The max size in bytes of a single web socket message.   
```csharp
public int MaxMessageSize { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
### Remarks
This is set to 1 megabyte by default. Setting it to 0 will   
disable size limiting and allow messages of any sizes. Setting it to 0 is not  
recommended in a production environment since it opens up the client  
to abuse via memory exhaustion.  
