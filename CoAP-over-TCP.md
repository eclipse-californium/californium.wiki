**Californium** currently have an experimental and incomplete implementation of [CoAP (Constrained Application Protocol) over TCP, TLS, and WebSockets - RFC8323](https://datatracker.ietf.org/doc/html/rfc8323)

The current implementation is based on [TCP connector](https://github.com/eclipse-californium/californium/tree/main/element-connector-tcp-netty) based on [Netty 4.x](https://netty.io/index.html).  
The idea about having a Client TCP connector based on [JDK only was raised by the past](https://github.com/eclipse-californium/californium/issues/1488#issuecomment-758536033) but there is nothing like this for now.

Here is an attempt to list already implemented and missing features.  
A minimal viable feature should probably implement all mandatory feature.

# CoAP over TCP

| Feature | Mandatory | Implemented | Comments |
| - | - | - | - | 
| [Message Format](https://datatracker.ietf.org/doc/html/rfc8323#section-3.2) | :heavy_check_mark: | :heavy_check_mark: | |
| [Capabilities and Settings Messages](https://datatracker.ietf.org/doc/html/rfc8323#section-5.3) |:heavy_check_mark: | :x: | From [3.3 .Message Transmission ](https://datatracker.ietf.org/doc/html/rfc8323#section-3.3) : <br> _Once a Transport Connection is established, each endpoint MUST send a CSM (see [Section 5.3](https://datatracker.ietf.org/doc/html/rfc8323#section-5.3)) as its first message on the connection. ...<br> ... Endpoints MUST treat a missing or invalid CSM as a connection error and abort the connection (see [Section 5.6](https://datatracker.ietf.org/doc/html/rfc8323#section-5.6))._ |
| [Keep Alive](https://datatracker.ietf.org/doc/html/rfc8323#section-3.4) |  | :question: | A minimal viable feature should at least ignore Keep Alive |
| [Ping/Pong](https://datatracker.ietf.org/doc/html/rfc8323#section-5.4) | :heavy_check_mark: | :question: | A minimal viable feature should at least answer to Ping with a Pong |
| Ping/Pong : [Custody Option](https://datatracker.ietf.org/doc/html/rfc8323#section-5.4.1) | | :x: | |
| [Release Messages](https://datatracker.ietf.org/doc/html/rfc8323#section-5.5) |  | :x: | |
| Release Messages : [Alternative-Address Option](https://datatracker.ietf.org/doc/html/rfc8323#section-5.5) | | :x: | |
| Release Messages : [Hold-Off](https://datatracker.ietf.org/doc/html/rfc8323#section-5.5) |  | :x: | |
| [Abort Messages](https://datatracker.ietf.org/doc/html/rfc8323#section-5.6) | :heavy_check_mark: | :x: | |
| Abort Messages : [Bad-CSM-Option](https://datatracker.ietf.org/doc/html/rfc8323#section-5.6) |  | :x: | |
| [Block-Wise Transfer](https://datatracker.ietf.org/doc/html/rfc8323#section-6) | | :heavy_check_mark: |  |
| Block-Wise Transfer : [BERT Option](https://datatracker.ietf.org/doc/html/rfc8323#section-6) | | :heavy_check_mark: | |
| [Observing Resource](https://datatracker.ietf.org/doc/html/rfc8323#section-7) | | :construction:  | Partially implemented, missing :<br> _"If the client observes one or more resources over a reliable transport, then the CoAP server ... MUST remove all entries associated with the client endpoint from the lists of observers when the connection either times out or is closed."_ |

# CoAP over TLS over TCP

| Feature | Mandatory | Implemented | Comments |
| - | - | - | - | 
| [PreSharedKey](https://datatracker.ietf.org/doc/html/rfc8323#section-9.1) | :heavy_check_mark: | :question: | _**"PreSharedKey"**, "RawPublicKey", or "Certificate" is mandatory to implement for the TLS binding, depending on the credential type used with the device. <br> A device compliant with the profile in this section MUST implement `TLS_PSK_WITH_AES_128_CCM_8` and follow the guidance from [this section](https://datatracker.ietf.org/doc/html/rfc7925#section-4.2)._|
| [RawPublicKey](https://datatracker.ietf.org/doc/html/rfc8323#section-9.1) | :heavy_check_mark: | :question: | _"PreSharedKey", **"RawPublicKey"**, or "Certificate" is mandatory to implement for the TLS binding, depending on the credential type used with the device. <br> A device compliant with the profile in this section MUST implement `TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8` and follow the guidance from [this section.](https://datatracker.ietf.org/doc/html/rfc7925#section-4.3)._ |
| [Certificate](https://datatracker.ietf.org/doc/html/rfc8323#section-9.1) | :heavy_check_mark: | :question: |_"PreSharedKey", "RawPublicKey", or **"Certificate"** is mandatory to implement for the TLS binding, depending on the credential type used with the device. <br> A device compliant with the profile in this section MUST implement `TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8` and follow the guidance from [this section](https://datatracker.ietf.org/doc/html/rfc7925#section-4.4)._  |

Note about CCM_8 mandatory cipher suite, there is [discussions](https://mailarchive.ietf.org/arch/msg/core/WnRInwF-j0uZmLggFh37ySljnwE/) to know if it should be deprecated or not.   
So a first minimal viable feature could start with cipher suites supported by JDK/netty (see [#1488-comment](https://github.com/eclipse-californium/californium/issues/1488#issuecomment-1307606810)).

# CoAP over WebSocket 

Nothing specific to WebSocket is currently implemented.