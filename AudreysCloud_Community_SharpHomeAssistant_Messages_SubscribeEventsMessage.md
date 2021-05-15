#### [SharpHomeAssistant](index 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## SubscribeEventsMessage Class
Subscribes to events on the event bus of the Home Assistant Instance.  
```csharp
public class SubscribeEventsMessage : AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [OutgoingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase') &#129106; [CommandMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_CommandMessageBase 'AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase') &#129106; SubscribeEventsMessage  
### Properties

***
[EventName](AudreysCloud_Community_SharpHomeAssistant_Messages_SubscribeEventsMessage_EventName 'AudreysCloud.Community.SharpHomeAssistant.Messages.SubscribeEventsMessage.EventName')

The name of the event to subscribe too. If left empty, then all events are subscribed to.  
### Methods

***
[GetMessageType()](AudreysCloud_Community_SharpHomeAssistant_Messages_SubscribeEventsMessage_GetMessageType() 'AudreysCloud.Community.SharpHomeAssistant.Messages.SubscribeEventsMessage.GetMessageType()')
