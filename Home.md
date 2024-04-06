<a name='assembly'></a>
# WwiseTools

## Contents

- [Client](#T-WaapiClient-Client 'WaapiClient.Client')
  - [Call(uri,args,options,timeout)](#M-WaapiClient-Client-Call-System-String,System-String,System-String,System-Int32- 'WaapiClient.Client.Call(System.String,System.String,System.String,System.Int32)')
  - [Close(timeout)](#M-WaapiClient-Client-Close-System-Int32- 'WaapiClient.Client.Close(System.Int32)')
  - [Connect(uri,timeout)](#M-WaapiClient-Client-Connect-System-String,System-Int32- 'WaapiClient.Client.Connect(System.String,System.Int32)')
  - [IsConnected()](#M-WaapiClient-Client-IsConnected 'WaapiClient.Client.IsConnected')
  - [Subscribe(topic,options,publishHandler////// ,timeout)](#M-WaapiClient-Client-Subscribe-System-String,System-String,WaapiClient-Wamp-PublishHandler,System-Int32- 'WaapiClient.Client.Subscribe(System.String,System.String,WaapiClient.Wamp.PublishHandler,System.Int32)')
  - [Unsubscribe(subscriptionId)](#M-WaapiClient-Client-Unsubscribe-System-Int32,System-Int32- 'WaapiClient.Client.Unsubscribe(System.Int32,System.Int32)')
- [ErrorException](#T-WaapiClient-Wamp-ErrorException 'WaapiClient.Wamp.ErrorException')
- [JsonClient](#T-WaapiClient-JsonClient 'WaapiClient.JsonClient')
  - [Call(uri,args,options,timeout)](#M-WaapiClient-JsonClient-Call-System-String,System-Object,System-Object,System-Int32- 'WaapiClient.JsonClient.Call(System.String,System.Object,System.Object,System.Int32)')
  - [Call(uri,args,options,timeout)](#M-WaapiClient-JsonClient-Call-System-String,Newtonsoft-Json-Linq-JObject,Newtonsoft-Json-Linq-JObject,System-Int32- 'WaapiClient.JsonClient.Call(System.String,Newtonsoft.Json.Linq.JObject,Newtonsoft.Json.Linq.JObject,System.Int32)')
  - [Close(timeout)](#M-WaapiClient-JsonClient-Close 'WaapiClient.JsonClient.Close')
  - [Connect(uri,timeout)](#M-WaapiClient-JsonClient-Connect-System-String,System-Int32- 'WaapiClient.JsonClient.Connect(System.String,System.Int32)')
  - [IsConnected()](#M-WaapiClient-JsonClient-IsConnected 'WaapiClient.JsonClient.IsConnected')
  - [Subscribe(topic,options,publishHandler,timeout)](#M-WaapiClient-JsonClient-Subscribe-System-String,System-Object,WaapiClient-JsonClient-PublishHandler,System-Int32- 'WaapiClient.JsonClient.Subscribe(System.String,System.Object,WaapiClient.JsonClient.PublishHandler,System.Int32)')
  - [Subscribe(topic,options,publishHandler,timeout)](#M-WaapiClient-JsonClient-Subscribe-System-String,Newtonsoft-Json-Linq-JObject,WaapiClient-JsonClient-PublishHandler,System-Int32- 'WaapiClient.JsonClient.Subscribe(System.String,Newtonsoft.Json.Linq.JObject,WaapiClient.JsonClient.PublishHandler,System.Int32)')
  - [Unsubscribe(subscriptionId,timeout)](#M-WaapiClient-JsonClient-Unsubscribe-System-Int32,System-Int32- 'WaapiClient.JsonClient.Unsubscribe(System.Int32,System.Int32)')
- [Messages](#T-WaapiClient-Wamp-Messages 'WaapiClient.Wamp.Messages')
- [PublishHandler](#T-WaapiClient-Wamp-PublishHandler 'WaapiClient.Wamp.PublishHandler')
- [Response](#T-WaapiClient-Wamp-Response 'WaapiClient.Wamp.Response')
- [TimeoutException](#T-WaapiClient-Wamp-TimeoutException 'WaapiClient.Wamp.TimeoutException')
- [Wamp](#T-WaapiClient-Wamp 'WaapiClient.Wamp')
  - [Call(uri,args,options)](#M-WaapiClient-Wamp-Call-System-String,System-String,System-String,System-Int32- 'WaapiClient.Wamp.Call(System.String,System.String,System.String,System.Int32)')
  - [Close(timeout)](#M-WaapiClient-Wamp-Close-System-Int32- 'WaapiClient.Wamp.Close(System.Int32)')
  - [Connect(host)](#M-WaapiClient-Wamp-Connect-System-String,System-Int32- 'WaapiClient.Wamp.Connect(System.String,System.Int32)')
  - [IsConnected()](#M-WaapiClient-Wamp-IsConnected 'WaapiClient.Wamp.IsConnected')
  - [Parse()](#M-WaapiClient-Wamp-Parse-System-String- 'WaapiClient.Wamp.Parse(System.String)')
  - [Receive()](#M-WaapiClient-Wamp-Receive-System-Int32- 'WaapiClient.Wamp.Receive(System.Int32)')
  - [ReceiveExpect(message,requestId)](#M-WaapiClient-Wamp-ReceiveExpect-WaapiClient-Wamp-Messages,System-Int32,System-Int32- 'WaapiClient.Wamp.ReceiveExpect(WaapiClient.Wamp.Messages,System.Int32,System.Int32)')
  - [Subscribe(topic,options,publishEvent,timeout)](#M-WaapiClient-Wamp-Subscribe-System-String,System-String,WaapiClient-Wamp-PublishHandler,System-Int32- 'WaapiClient.Wamp.Subscribe(System.String,System.String,WaapiClient.Wamp.PublishHandler,System.Int32)')
  - [Unsubscribe(subscriptionId)](#M-WaapiClient-Wamp-Unsubscribe-System-Int32,System-Int32- 'WaapiClient.Wamp.Unsubscribe(System.Int32,System.Int32)')
- [WwiseUtility](#T-WwiseTools-Utils-WwiseUtility 'WwiseTools.Utils.WwiseUtility')

<a name='T-WaapiClient-Client'></a>
## Client `type`

##### Namespace

WaapiClient

##### Summary

The Waapi Client provide a core interface to Waapi using strings only. You will need to provide your own JSON serialization.

<a name='M-WaapiClient-Client-Call-System-String,System-String,System-String,System-Int32-'></a>
### Call(uri,args,options,timeout) `method`

##### Summary

Call a WAAPI remote procedure. Refer to WAAPI reference documentation for a list of URIs and their arguments and options.

##### Returns

A JSON string with the result of the Remote Procedure Call.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The URI of the remote procedure. |
| args | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The arguments of the remote procedure. |
| options | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The options the remote procedure. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-Client-Close-System-Int32-'></a>
### Close(timeout) `method`

##### Summary

Close the connection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-Client-Connect-System-String,System-Int32-'></a>
### Connect(uri,timeout) `method`

##### Summary

Connect to a running instance of Wwise Authoring.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | URI to connect. Usually the WebSocket protocol (ws:) followed by the hostname and port, followed by waapi. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

##### Example

Connect("ws://localhost:8080/waapi")

<a name='M-WaapiClient-Client-IsConnected'></a>
### IsConnected() `method`

##### Summary

Return true if the client is connected and ready for operations.

##### Parameters

This method has no parameters.

<a name='M-WaapiClient-Client-Subscribe-System-String,System-String,WaapiClient-Wamp-PublishHandler,System-Int32-'></a>
### Subscribe(topic,options,publishHandler////// ,timeout) `method`

##### Summary

Subscribe to WAAPI topic. Refer to WAAPI reference documentation for a list of topics and their options.

##### Returns

Subscription id, that you can use to unsubscribe.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to which subscribe. |
| options | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The options the subscription. |
| publishHandler//////  | [WaapiClient.Wamp.PublishHandler](#T-WaapiClient-Wamp-PublishHandler 'WaapiClient.Wamp.PublishHandler') | The delegate function to call when the topic is published. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-Client-Unsubscribe-System-Int32,System-Int32-'></a>
### Unsubscribe(subscriptionId) `method`

##### Summary

Unsubscribe from a subscription.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| subscriptionId | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The subscription id received from the initial subscription. |

<a name='T-WaapiClient-Wamp-ErrorException'></a>
## ErrorException `type`

##### Namespace

WaapiClient.Wamp

##### Summary

Exception thrown during WAMP operations.

<a name='T-WaapiClient-JsonClient'></a>
## JsonClient `type`

##### Namespace

WaapiClient

##### Summary

The JsonClient provides an abstraction layer over the base Waapi Client and wraps everything under Newtonsoft.Json.Linq.JObject for convenience.

<a name='M-WaapiClient-JsonClient-Call-System-String,System-Object,System-Object,System-Int32-'></a>
### Call(uri,args,options,timeout) `method`

##### Summary

Call a WAAPI remote procedure. Refer to WAAPI reference documentation for a list of URIs and their arguments and options.

##### Returns

A Newtonsoft.Json.Linq.JObject with the result of the Remote Procedure Call.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The URI of the remote procedure. |
| args | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The arguments of the remote procedure. C# anonymous objects will be automatically serialized to Json. |
| options | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The options the remote procedure. C# anonymous objects will be automatically serialized to Json. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-JsonClient-Call-System-String,Newtonsoft-Json-Linq-JObject,Newtonsoft-Json-Linq-JObject,System-Int32-'></a>
### Call(uri,args,options,timeout) `method`

##### Summary

Call a WAAPI remote procedure. Refer to WAAPI reference documentation for a list of URIs and their arguments and options.

##### Returns

A Newtonsoft.Json.Linq.JObject with the result of the Remote Procedure Call.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The URI of the remote procedure. |
| args | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | The arguments of the remote procedure as a Newtonsoft.Json.Linq.JObject |
| options | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | The options the remote procedure as a Newtonsoft.Json.Linq.JObject. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-JsonClient-Close'></a>
### Close(timeout) `method`

##### Summary

Close the connection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [M:WaapiClient.JsonClient.Close](#T-M-WaapiClient-JsonClient-Close 'M:WaapiClient.JsonClient.Close') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-JsonClient-Connect-System-String,System-Int32-'></a>
### Connect(uri,timeout) `method`

##### Summary

Connect to a running instance of Wwise Authoring.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | URI to connect. Usually the WebSocket protocol (ws:) followed by the hostname and port, followed by waapi. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

##### Example

Connect("ws://localhost:8080/waapi")

<a name='M-WaapiClient-JsonClient-IsConnected'></a>
### IsConnected() `method`

##### Summary

Return true if the client is connected and ready for operations.

##### Parameters

This method has no parameters.

<a name='M-WaapiClient-JsonClient-Subscribe-System-String,System-Object,WaapiClient-JsonClient-PublishHandler,System-Int32-'></a>
### Subscribe(topic,options,publishHandler,timeout) `method`

##### Summary

Subscribe to a topic. Refer to WAAPI reference documentation to obtain the list of topics available.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Topic to subscribe |
| options | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Option for the subscrition. |
| publishHandler | [WaapiClient.JsonClient.PublishHandler](#T-WaapiClient-JsonClient-PublishHandler 'WaapiClient.JsonClient.PublishHandler') | Delegate that will be executed when the topic is pusblished. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-JsonClient-Subscribe-System-String,Newtonsoft-Json-Linq-JObject,WaapiClient-JsonClient-PublishHandler,System-Int32-'></a>
### Subscribe(topic,options,publishHandler,timeout) `method`

##### Summary

Subscribe to a topic. Refer to WAAPI reference documentation to obtain the list of topics available.

##### Returns

The subscription id assigned to the subscription. Store the id to call Unsubscribe.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Topic to subscribe |
| options | [Newtonsoft.Json.Linq.JObject](#T-Newtonsoft-Json-Linq-JObject 'Newtonsoft.Json.Linq.JObject') | Option for the subscrition. |
| publishHandler | [WaapiClient.JsonClient.PublishHandler](#T-WaapiClient-JsonClient-PublishHandler 'WaapiClient.JsonClient.PublishHandler') | Delegate that will be executed when the topic is pusblished. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-JsonClient-Unsubscribe-System-Int32,System-Int32-'></a>
### Unsubscribe(subscriptionId,timeout) `method`

##### Summary

Unsubscribe from a subscription.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| subscriptionId | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The subscription id received from the initial subscription. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='T-WaapiClient-Wamp-Messages'></a>
## Messages `type`

##### Namespace

WaapiClient.Wamp

##### Summary

Messages ids defined by the WAMP protocol

<a name='T-WaapiClient-Wamp-PublishHandler'></a>
## PublishHandler `type`

##### Namespace

WaapiClient.Wamp

##### Summary

Publish events are delegates registered with Subscribe.

<a name='T-WaapiClient-Wamp-Response'></a>
## Response `type`

##### Namespace

WaapiClient.Wamp

##### Summary

Encapsulate a response from the server.

<a name='T-WaapiClient-Wamp-TimeoutException'></a>
## TimeoutException `type`

##### Namespace

WaapiClient.Wamp

##### Summary

Exception thrown during WAMP operations when the timeout is reached.

<a name='T-WaapiClient-Wamp'></a>
## Wamp `type`

##### Namespace

WaapiClient

##### Summary

WAMP protocol implementation using only strings and regular expressions. This implements only a subset of the WAMP feature set and is only compatible with Wwise.

<a name='M-WaapiClient-Wamp-Call-System-String,System-String,System-String,System-Int32-'></a>
### Call(uri,args,options) `method`

##### Summary

Invoke an RPC function from the uri

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | URI of the function |
| args | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Arguments |
| options | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Options |

<a name='M-WaapiClient-Wamp-Close-System-Int32-'></a>
### Close(timeout) `method`

##### Summary

Close the connection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-Wamp-Connect-System-String,System-Int32-'></a>
### Connect(host) `method`

##### Summary

Connect to the specified host, handshake and prepare the listening task.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The URI of the host, usually something like ws://host:port |

<a name='M-WaapiClient-Wamp-IsConnected'></a>
### IsConnected() `method`

##### Summary

Tell the connection state of the WebSocket client.

##### Returns

Return true if the connection is open and ready.

##### Parameters

This method has no parameters.

<a name='M-WaapiClient-Wamp-Parse-System-String-'></a>
### Parse() `method`

##### Summary

Parse a WAMP message from the server.

##### Parameters

This method has no parameters.

<a name='M-WaapiClient-Wamp-Receive-System-Int32-'></a>
### Receive() `method`

##### Summary

Wait for the next response

##### Returns

The response from the server.

##### Parameters

This method has no parameters.

<a name='M-WaapiClient-Wamp-ReceiveExpect-WaapiClient-Wamp-Messages,System-Int32,System-Int32-'></a>
### ReceiveExpect(message,requestId) `method`

##### Summary

Wait for the next response and do some validation on the response

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [WaapiClient.Wamp.Messages](#T-WaapiClient-Wamp-Messages 'WaapiClient.Wamp.Messages') | What message to expect |
| requestId | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | What request id to expect |

<a name='M-WaapiClient-Wamp-Subscribe-System-String,System-String,WaapiClient-Wamp-PublishHandler,System-Int32-'></a>
### Subscribe(topic,options,publishEvent,timeout) `method`

##### Summary

Subscribe to a WAMP topic.

##### Returns

Subscription id, that you can use to unsubscribe.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to which subscribe. |
| options | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The options the subscription. |
| publishEvent | [WaapiClient.Wamp.PublishHandler](#T-WaapiClient-Wamp-PublishHandler 'WaapiClient.Wamp.PublishHandler') | The delegate function to call when the topic is published. |
| timeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum timeout in milliseconds for the function to execute. Will raise Waapi.TimeoutException when timeout is reached. |

<a name='M-WaapiClient-Wamp-Unsubscribe-System-Int32,System-Int32-'></a>
### Unsubscribe(subscriptionId) `method`

##### Summary

Unsubscribe from a subscription.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| subscriptionId | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The subscription id received from the initial subscription. |

<a name='T-WwiseTools-Utils-WwiseUtility'></a>
## WwiseUtility `type`

##### Namespace

WwiseTools.Utils

##### Summary

Standard Wwise Utility class for WAAPI operations.
