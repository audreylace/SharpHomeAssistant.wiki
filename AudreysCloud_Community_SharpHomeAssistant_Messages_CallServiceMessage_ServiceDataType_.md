#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## CallServiceMessage&lt;ServiceDataType&gt; Class
Message sent to invoke a service action.  
```csharp
public class CallServiceMessage<ServiceDataType> : AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase
```
#### Type parameters
<a name='AudreysCloud_Community_SharpHomeAssistant_Messages_CallServiceMessage_ServiceDataType__ServiceDataType'></a>
`ServiceDataType`  
Type of the ServiceData field.
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [OutgoingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase') &#129106; [CommandMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_CommandMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase') &#129106; CallServiceMessage&lt;ServiceDataType&gt;  
### Properties

***
[Domain](AudreysCloud_Community_SharpHomeAssistant_Messages_CallServiceMessage_ServiceDataType__Domain.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CallServiceMessage&lt;ServiceDataType&gt;.Domain')

The domain of the service. Aka light in "light.turn_on."  

***
[Service](AudreysCloud_Community_SharpHomeAssistant_Messages_CallServiceMessage_ServiceDataType__Service.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CallServiceMessage&lt;ServiceDataType&gt;.Service')

The service name, aka, turn_on in "light.turn_on."  

***
[ServiceData](AudreysCloud_Community_SharpHomeAssistant_Messages_CallServiceMessage_ServiceDataType__ServiceData.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CallServiceMessage&lt;ServiceDataType&gt;.ServiceData')

Arguemnts to send to the service.  
### Methods

***
[GetMessageType()](AudreysCloud_Community_SharpHomeAssistant_Messages_CallServiceMessage_ServiceDataType__GetMessageType().md 'AudreysCloud.Community.SharpHomeAssistant.Messages.CallServiceMessage&lt;ServiceDataType&gt;.GetMessageType()')
