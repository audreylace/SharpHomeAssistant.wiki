#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## CommandMessageBase Class
Base class of all outgoing command messages.  
```csharp
public abstract class CommandMessageBase : AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [OutgoingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase') &#129106; CommandMessageBase  

Derived  
&#8627; [CallServiceMessage&lt;ServiceDataType&gt;](AudreysCloud_Community_SharpHomeAssistant_Messages_CallServiceMessage_ServiceDataType_.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CallServiceMessage&lt;ServiceDataType&gt;')  
&#8627; [FetchStatesMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_FetchStatesMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.FetchStatesMessage')  
&#8627; [PingMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_PingMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.PingMessage')  
&#8627; [SubscribeEventsMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_SubscribeEventsMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.SubscribeEventsMessage')  
&#8627; [UnsubscribeEventsMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_UnsubscribeEventsMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.UnsubscribeEventsMessage')  
### Properties

***
[CommandId](AudreysCloud_Community_SharpHomeAssistant_Messages_CommandMessageBase_CommandId.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase.CommandId')

The ID of this command. The response will reference this ID.  
