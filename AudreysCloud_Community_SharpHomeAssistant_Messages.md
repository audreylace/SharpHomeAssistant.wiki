#### [SharpHomeAssistant](index 'index')
## AudreysCloud.Community.SharpHomeAssistant.Messages Namespace
### Classes

***
[CallServiceMessage&lt;ServiceDataType&gt;](AudreysCloud_Community_SharpHomeAssistant_Messages_CallServiceMessage_ServiceDataType_ 'AudreysCloud.Community.SharpHomeAssistant.Messages.CallServiceMessage&lt;ServiceDataType&gt;')

Message sent to invoke a service action.  

***
[CommandMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_CommandMessageBase 'AudreysCloud.Community.SharpHomeAssistant.Messages.CommandMessageBase')

Base class of all outgoing command messages.  

***
[EventMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_EventMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.EventMessage')

Message sent by the remote instance as part of an active event subscription.  

***
[FetchStatesMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_FetchStatesMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.FetchStatesMessage')

Message to send to get all of the states of the home assistant instance.  

***
[IncomingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_IncomingMessageBase 'AudreysCloud.Community.SharpHomeAssistant.Messages.IncomingMessageBase')

Base class of all incoming messages.  

***
[OutgoingMessageBase](AudreysCloud_Community_SharpHomeAssistant_Messages_OutgoingMessageBase 'AudreysCloud.Community.SharpHomeAssistant.Messages.OutgoingMessageBase')

Base class of all outgoing messages.  

***
[PingMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_PingMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.PingMessage')

Connection ping message. Used to keep the websocket connection open in periods of low activity. Note, you must manualy send it. The connection will not do it for you automatically.  

***
[PongMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_PongMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.PongMessage')

Pong message sent back in response to a ping message.  

***
[ResultMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_ResultMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.ResultMessage')

Result message representing the results of a command message.  

***
[ResultMessageErrorDetails](AudreysCloud_Community_SharpHomeAssistant_Messages_ResultMessageErrorDetails 'AudreysCloud.Community.SharpHomeAssistant.Messages.ResultMessageErrorDetails')

Details about why the command failed.  

***
[SubscribeEventsMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_SubscribeEventsMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.SubscribeEventsMessage')

Subscribes to events on the event bus of the Home Assistant Instance.  

***
[UnknownMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_UnknownMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.UnknownMessage')

Represents a message with no defined C# class to represent it.  

***
[UnsubscribeEventsMessage](AudreysCloud_Community_SharpHomeAssistant_Messages_UnsubscribeEventsMessage 'AudreysCloud.Community.SharpHomeAssistant.Messages.UnsubscribeEventsMessage')

Message sent to stop receiving the events initially subscribed to via the SubscribeEventsMessage.  
