#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages').[OutgoingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase')
## OutgoingMessageBase.GetMessageType() Method
Derived classes override this method to declare the message type. This will be used  
to populate the type entry of the outging message.  
```csharp
protected abstract string GetMessageType();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
String identifying the message type.
