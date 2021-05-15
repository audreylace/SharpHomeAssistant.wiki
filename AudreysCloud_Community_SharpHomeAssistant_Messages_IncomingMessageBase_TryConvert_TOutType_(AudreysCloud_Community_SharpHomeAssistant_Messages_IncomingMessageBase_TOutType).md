#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages').[IncomingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase')
## IncomingMessageBase.TryConvert&lt;TOutType&gt;(IncomingMessageBase, TOutType) Method
Attempts to convert a IncomingBaseMessage into the desired message type.  
```csharp
public static bool TryConvert<TOutType>(AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase messageToConvert, out TOutType convertedMessage)
    where TOutType : AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase;
```
#### Type parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TryConvert_TOutType_(AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TOutType)_TOutType'></a>
`TOutType`  
The type to convert the message base into.
  
#### Parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TryConvert_TOutType_(AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TOutType)_messageToConvert'></a>
`messageToConvert` [IncomingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase')  
The message to convert
  
<a name='AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TryConvert_TOutType_(AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TOutType)_convertedMessage'></a>
`convertedMessage` [TOutType](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TryConvert_TOutType_(AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TOutType).md#AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TryConvert_TOutType_(AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_TOutType)_TOutType 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase.TryConvert&lt;TOutType&gt;(AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase, TOutType).TOutType')  
The converted message. This will be null if the conversion fails.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the message conversion was a success.
