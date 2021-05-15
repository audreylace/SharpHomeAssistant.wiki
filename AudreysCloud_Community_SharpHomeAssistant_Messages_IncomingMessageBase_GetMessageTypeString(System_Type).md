#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages').[IncomingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase')
## IncomingMessageBase.GetMessageTypeString(Type) Method
Returns the string value of message type.  
  
Application code should use TryConvert instead of this method. This method's main purpose  
is to support json conversions and other internal operations.  
```csharp
public static string GetMessageTypeString(System.Type messageType);
```
#### Parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase_GetMessageTypeString(System_Type)_messageType'></a>
`messageType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
The C# type to extract the message string from.
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
String value of the message type as specified in IncomingMessageTypeAttribute.
