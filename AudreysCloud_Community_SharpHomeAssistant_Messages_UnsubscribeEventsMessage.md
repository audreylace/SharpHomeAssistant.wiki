#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## UnsubscribeEventsMessage Class
Message sent to stop receiving the events initially subscribed to via the SubscribeEventsMessage.  
```csharp
public class UnsubscribeEventsMessage : AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [OutgoingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase') &#129106; [CommandMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_CommandMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase') &#129106; UnsubscribeEventsMessage  
### Properties

***
[Subscription](AudreysCloud_Community_SharpHomeAssistant_Messages_UnsubscribeEventsMessage_Subscription.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.UnsubscribeEventsMessage.Subscription')

The command id of the initial SubscribeEventsMessage.  
### Methods

***
[GetMessageType()](AudreysCloud_Community_SharpHomeAssistant_Messages_UnsubscribeEventsMessage_GetMessageType().md 'AudreysCloud.Community.SharpHomeAssistant.Messages.UnsubscribeEventsMessage.GetMessageType()')

Used by OutgoingMessageBase to populate the message type field. Message type field is used  
by the remote home assistant instance to know what type of message this is.  
