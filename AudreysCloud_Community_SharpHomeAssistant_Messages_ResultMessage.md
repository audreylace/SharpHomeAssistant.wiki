#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant.Messages](AudreysCloud_Community_SharpHomeAssistant_Messages.md 'AudreysCloud.Community.SharpHomeAssistant.Messages')
## ResultMessage Class
Result message representing the results of a command message.  
```csharp
public class ResultMessage : AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [IncomingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase') &#129106; ResultMessage  
### Properties

***
[CommandId](AudreysCloud_Community_SharpHomeAssistant_Messages_ResultMessage_CommandId.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.ResultMessage.CommandId')

The ID of the initial command sent out.  

***
[ErrorDetails](AudreysCloud_Community_SharpHomeAssistant_Messages_ResultMessage_ErrorDetails.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.ResultMessage.ErrorDetails')

If success is false then this will have details about why the command did not execute correctly.  

***
[Result](AudreysCloud_Community_SharpHomeAssistant_Messages_ResultMessage_Result.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.ResultMessage.Result')

Data sent back as a result of the command. This is a JsonElement.  

***
[Success](AudreysCloud_Community_SharpHomeAssistant_Messages_ResultMessage_Success.md 'AudreysCloud.Community.SharpHomeAssistant.Messages.ResultMessage.Success')

True when the action was a success.  
