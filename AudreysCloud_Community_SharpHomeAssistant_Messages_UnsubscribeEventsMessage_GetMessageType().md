#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages').[UnsubscribeEventsMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_UnsubscribeEventsMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.UnsubscribeEventsMessage')
## UnsubscribeEventsMessage.GetMessageType() Method
Used by OutgoingMessageBase to populate the message type field. Message type field is used  
by the remote home assistant instance to know what type of message this is.  
```csharp
protected override string GetMessageType();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
String identifying this message type.
