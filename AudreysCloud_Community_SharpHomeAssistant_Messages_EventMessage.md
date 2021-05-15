#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## EventMessage Class
Message sent by the remote instance as part of an active event subscription.  
```csharp
public class EventMessage : AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [IncomingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase') &#129106; EventMessage  
### Properties

***
[CommandId](AudreysCloud_Community_SharpHomeAssistant_Messages_EventMessage_CommandId.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.EventMessage.CommandId')

The ID of this event subscription. This is the ID of the initial SubscribeEventsMessage command.  

***
[Event](AudreysCloud_Community_SharpHomeAssistant_Messages_EventMessage_Event.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.EventMessage.Event')

The Event data. If present, this will be a JsonElement per the specs of System.Text.Json.  
