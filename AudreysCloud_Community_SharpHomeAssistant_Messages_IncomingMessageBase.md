#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## IncomingMessageBase Class
Base class of all incoming messages.  
```csharp
public abstract class IncomingMessageBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; IncomingMessageBase  

Derived  
&#8627; [EventMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_EventMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.EventMessage')  
&#8627; [PongMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_PongMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.PongMessage')  
&#8627; [ResultMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_ResultMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.ResultMessage')  
&#8627; [UnknownMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_UnknownMessage.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.UnknownMessage')  
### Fields

***
[PropertyTypeJsonName](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_PropertyTypeJsonName.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase.PropertyTypeJsonName')

Name of the JSON type field used to identify the type of message this is.  
### Properties

***
[MessageType](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_MessageType.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase.MessageType')

String identifying the type of this message.  
### Methods

***
[GetMessageTypeString(Type)](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_GetMessageTypeString(System_Type).md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase.GetMessageTypeString(System.Type)')

Returns the string value of message type.  
  
Application code should use TryConvert instead of this method. This method's main purpose  
is to support json conversions and other internal operations.  

***
[TryConvert&lt;TOutType&gt;(IncomingMessageBase, TOutType)](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TryConvert_TOutType_(AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TOutType).md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase.TryConvert&lt;TOutType&gt;(AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase, TOutType)')

Attempts to convert a IncomingBaseMessage into the desired message type.  
