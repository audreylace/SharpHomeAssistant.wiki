#### [SharpHomeAssistant](index 'index')
### [AudreysCloud.Community.SharpHomeAssistant](AudreysCloud_Community_SharpHomeAssistant 'AudreysCloud.Community.SharpHomeAssistant')
## SharpHomeAssistantConnection Class
Class used to consume the Home Assistant WebSocket API.  
https://developers.home-assistant.io/docs/api/websocket/  
```csharp
public sealed class SharpHomeAssistantConnection
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SharpHomeAssistantConnection  
### Constructors

***
[SharpHomeAssistantConnection()](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SharpHomeAssistantConnection() 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.SharpHomeAssistantConnection()')

Default constructor for the class.  
### Fields

***
[_sendChannel](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__sendChannel 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._sendChannel')


***
[_sendTask](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection__sendTask 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection._sendTask')

### Properties

***
[AccessToken](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_AccessToken 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.AccessToken')

The access token used to authenticate this connection with the remote Home Assistant instance.  

***
[MaxMessageSize](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_MaxMessageSize 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.MaxMessageSize')

The max size in bytes of a single web socket message.   

***
[State](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_State 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.State')

State of the connection.  
### Methods

***
[Abort()](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_Abort() 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.Abort()')

Aborts the websocket connection as well as all internal operations. This class can not be re-used after calling this.  

***
[CloseAsync(CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_CloseAsync(System_Threading_CancellationToken) 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.CloseAsync(System.Threading.CancellationToken)')

Closes down the connection gracefully.  

***
[ConnectAsync(Uri, CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectAsync(System_Uri_System_Threading_CancellationToken) 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.ConnectAsync(System.Uri, System.Threading.CancellationToken)')

This method opens a websocket connection to the Home Assistant server at the provided uri and does the authentication handshake.  

***
[ConnectUsingSocketAsync(WebSocket, CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ConnectUsingSocketAsync(System_Net_WebSockets_WebSocket_System_Threading_CancellationToken) 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.ConnectUsingSocketAsync(System.Net.WebSockets.WebSocket, System.Threading.CancellationToken)')

This method should be used if you already have an open active websocket connection to a Home Assistant instance but have not yet completed the authentication phase.  
  
https://developers.home-assistant.io/docs/api/websocket/#authentication-phase  
  

***
[ReceiveMessageAsync(CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_ReceiveMessageAsync(System_Threading_CancellationToken) 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.ReceiveMessageAsync(System.Threading.CancellationToken)')

Receives a message from the remote Home Assistant server.  

***
[SendMessageAsync&lt;TMessageType&gt;(TMessageType, CancellationToken)](AudreysCloud_Community_SharpHomeAssistant_SharpHomeAssistantConnection_SendMessageAsync_TMessageType_(TMessageType_System_Threading_CancellationToken) 'AudreysCloud.Community.SharpHomeAssistant.SharpHomeAssistantConnection.SendMessageAsync&lt;TMessageType&gt;(TMessageType, System.Threading.CancellationToken)')

Sends a message to the Home Assistant server.  
