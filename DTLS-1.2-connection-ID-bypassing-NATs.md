## The DTLS internet pain

For DTLS 1.2 it's essential, that records are encoded and decoded with connection keys negotiated during the handshake. Those keys are associated with the peer's IP endpoint, the source ip-address and port. That works well, if the network is fully controlled and static. In the NATed internet, it is an impossible task. Without exchanging records that association is usually only valid for a couple of seconds (e.g. 30-180s). When a new record arrives after a quite periods, that association is lost and so the negotiated keys could not be determined. As consequences a new handshake is required. Even a short resumption handshake uses often more bytes than the effective payload.

One important part to overcome that is [draft-ietf-tls-dtls-connection-id](https://www.ietf.org/archive/id/draft-ietf-tls-dtls-connection-id-05.txt). It introduces a new record type TLS12_CID (25 / 0x19), which contains a connection id. That connection id is then used to associate the negotiated keys instead of the ephemeral IP endpoint. With that, DTLS 1.2 works now great even in the NATed internet! Your peer may became easier traceable by the traffic with that cid, but many scenarios will benefit more from the achieved reliability then they benefit from the identity privacy without the cid.

## DTLS 1.2 CID cloud demonstration

Californium's sandbox already supports the DTLS 1.2 Connection ID, even if the IANA assignment for the standardised numbers is still pending (2019-May-31). Scandium 2.0.0-M15 uses TLS12_CID(25/0x19) for the new record type and CONNECTION_ID(52/0x34) for the new hello extension type. That 52 is in the meantime assigned for an other extension. Both number will be updated to their final values, when the IANA finish the early assignment of these code-points. Until that, DTLS 1.2 Connection ID implementations may use different values and therefore may not be interoperable.

The sandbox could be reached by coaps://californium.eclipse.org . To demonstrate the effectiveness of the DTLS 1.2 Connection ID, californium offers a Android client App. This App is still "work in progress", but brave ones may build it on their own.

### Build the Cf-CloudCoap App for Android ###

The App is currently not available as build and requires a "Android Studio" to build it. You may need to get common with the Android Studio, this Wiki doesn't cover the use of it in details.
Download the [Android Studio](https://developer.android.com/studio) and install it. The App targets Android API 26 (Oreo, 8.0) and supports Android API 19 (KitKat, 4.4) as minimum with reduced functionality. Therefore install the SDK for API 26 using the "Manager for the Android SDK and Tools used by Android Studio".

Checkout the branch "wip_cloudcoap_android" from this californium repository. Import the project "demo_apps/cf-cloudcoap-android" project and build it. Enable the developer mode on your android device (that depends on your device so search the web for it) and connect it to your PC. Then use Android Studio to deploy the build Cf-CloudCoap App to your device.
