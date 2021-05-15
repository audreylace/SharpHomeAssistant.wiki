#### [SharpHomeAssistant](index.md 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant.md 'AudreysCloud.Community.SharpHomeAssistant')
## SharpHomeAssistantConnection Class
Class used to consume the Home Assistant WebSocket API.  
https://developers.home-assistant.io/docs/api/websocket/  
```csharp
public sealed class SharpHomeAssistantConnection
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SharpHomeAssistantConnection  
### Constructors

***
[SharpHomeAssistantConnection()](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SharpHomeAssistantConnection().md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.SharpHomeAssistantConnection()')

Default constructor for the class.  
### Fields

***
[_forceShutdown](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__forceShutdown.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._forceShutdown')

Cancellation source used to stop all async operations in the class. All async operations  
should subscribe to token source. This source is cancelled when abort is called.   
Code is not expected to gracefully recover from this as once this cancellation source  
is cancelled the class is put into the abort state.  

***
[_receiveChannel](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__receiveChannel.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._receiveChannel')

Channel used to pass messages read from the websocket connection to receivers with backpressure.  

***
[_receiveTask](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__receiveTask.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._receiveTask')

Running receive task. Places messages on the write channel sent from the remote HA instance over the websocket.  

***
[_sendChannel](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__sendChannel.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._sendChannel')

Channel used to pass messages to write from consumers to the websocket connection with backpressure.  

***
[_sendTask](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__sendTask.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._sendTask')

Running send task. Consumes messages off of the write channel and sends them to the remote HA instance over the websocket.  

***
[_socket](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__socket.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._socket')

The websocket that is used to connect to the Home Assistant instance.
### Properties

***
[_jsonSerializerOptions](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__jsonSerializerOptions.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._jsonSerializerOptions')

Json options used to control Json serialization/unserialization.  

***
[AccessToken](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_AccessToken.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.AccessToken')

The access token used to authenticate this connection with the remote Home Assistant instance.  

***
[MaxMessageSize](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_MaxMessageSize.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.MaxMessageSize')

The max size in bytes of a single web socket message.   

***
[State](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_State.md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.State')

State of the connection.  
### Methods

***
[Abort()](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_Abort().md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.Abort()')

Aborts the websocket connection as well as all internal operations. This class can not be re-used after calling this.  

***
[CloseAsync(CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_CloseAsync(System_Threading_CancellationToken).md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.CloseAsync(System.Threading.CancellationToken)')

Closes down the connection gracefully.  

***
[ConnectAsync(Uri, CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectAsync(System_Uri_System_Threading_CancellationToken).md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.ConnectAsync(System.Uri, System.Threading.CancellationToken)')

This method opens a websocket connection to the Home Assistant server at the provided uri and does the authentication handshake.  

***
[ConnectUsingSocketAsync(WebSocket, CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectUsingSocketAsync(System_Net_WebSockets_WebSocket_System_Threading_CancellationToken).md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.ConnectUsingSocketAsync(System.Net.WebSockets.WebSocket, System.Threading.CancellationToken)')

This method should be used if you already have an open active websocket connection to a Home  
Assistant instance but have not yet completed the authentication phase.  
  
https://developers.home-assistant.io/docs/api/websocket/#authentication-phase  
  

***
[ReceiveMessageAsync(CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ReceiveMessageAsync(System_Threading_CancellationToken).md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.ReceiveMessageAsync(System.Threading.CancellationToken)')

Receives a message from the remote Home Assistant server.  

***
[SendMessageAsync&lt;TMessageType&gt;(TMessageType, CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SendMessageAsync_TMessageType_(TMessageType_System_Threading_CancellationToken).md 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.SendMessageAsync&lt;TMessageType&gt;(TMessageType, System.Threading.CancellationToken)')

Sends a message to the Home Assistant server.  
