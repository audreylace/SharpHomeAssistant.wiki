#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## OutgoingMessageBase Class
Base class of all outgoing messages.  
```csharp
public abstract class OutgoingMessageBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; OutgoingMessageBase  

Derived  
&#8627; [CommandMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_CommandMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase')  
### Properties

***
[MessageType](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase_MessageType.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase.MessageType')

Type field of the message used by the Home Assistant instance to know what type of message this is.  
### Methods

***
[GetMessageType()](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase_GetMessageType().md 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase.GetMessageType()')

Derived classes override this method to declare the message type. This will be used  
to populate the type entry of the outging message.  
