# Links to research information about CoAP or DTLS 1.2

**Please note:** the links are external resources and may change from time to time. If you find a stale or invalid one, please report that with an issue or e-mail. Thanks in advance.

## General

### IETF / core-wg

[mail archive](https://mailarchive.ietf.org/arch/browse/core/)

[github](https://github.com/core-wg)

[wiki](https://github.com/core-wg/wiki/wiki)

[iana (Internet Assigned Numbers Authority)](https://www.iana.org/assignments/core-parameters/core-parameters.xhtml)

[Constrained Application Protocol (CoAP): Corrections and Clarifications](https://github.com/core-wg/corrclar)

### IETF / tls-wg

[mail archive](https://mailarchive.ietf.org/arch/browse/tls/)

[github](https://github.com/tlswg)

[wiki](https://github.com/tlswg/tlswg-wiki)

[iana  (Internet Assigned Numbers Authority)](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml)

## Overviews Of Implementations

[coap.technology](http://coap.technology/impls.html)

[opensourcelibs.com](https://opensourcelibs.com/libs/coap)

## Performance analysis

[Analysis of CoAP Implementations for Industrial Internet of Things: A Survey](https://www.researchgate.net/publication/317546381_Analysis_of_CoAP_Implementations_for_Industrial_Internet_of_Things_A_Survey)

It compares single request processing. 
The benefits from using californium comes with many clients at a moderate request rate each. Californium is able to process about 30.000 request per second (in sum) from several thousand clients using encryption on a J5005 (4x1.5 GHz CPU, 16 GB Ram).

[Impact of CoAP and MQTT on NB-IoT System Performance](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6338939/)

In my experience, using DTLS 1.2 with CID enables a CAT-NB (NB-IoT) modem to send data encrypted (package < 280 bytes) from sleep-mode (PSM) into the cloud and back in about 4s. That's hard to beat.

[Content Object Security in the Internet of Things: Challenges, Prospects, and Emerging Solutions](http://ilab-pub.imp.fu-berlin.de/papers/gasw-cosit-22.pdf)

Focus on the usage of protocol-translating gateways and hops (coap2coap-proxies). 

## Security - DTLS / CoAP

[NIST database of known CoAP vulnerabilities](https://nvd.nist.gov/vuln/search#/nvd/home?keyword=coap&resultType=records)

[NIST database of known DTLS vulnerabilities](https://nvd.nist.gov/vuln/search#/nvd/home?keyword=dtls&resultType=records)

[NIST database of known Californium vulnerabilities](https://nvd.nist.gov/vuln/search#/nvd/home?keyword=californium&resultType=records)

[NIST database of known tinyDtls vulnerabilities](https://nvd.nist.gov/vuln/search#/nvd/home?keyword=tinydtls&resultType=records)

[CISA UDP-Based Amplification Attacks](https://www.cisa.gov/uscert/ncas/alerts/TA14-017A)

["the coap protocol is the next big thing for ddos attacks"](https://www.zdnet.com/article/the-coap-protocol-is-the-next-big-thing-for-ddos-attacks/)

[The Fragility of Industrial IoT’s Data Backbone](https://documents.trendmicro.com/assets/white_papers/wp-the-fragility-of-industrial-IoTs-data-backbone.pdf?v1)

[Carsten Bormann, core-email-list, about the above links](https://mailarchive.ietf.org/arch/msg/core/Gsqtx7e3QbKr52yL0vOAM4w8vKA/)

Using coap without encryption in the public internet is hopefully something very temporary.
The statements about using [RFC 7959 - Blockwise](https://tools.ietf.org/html/rfc7959) seems to be wrong, because a peer can not request larger blocks than the other peer offers. Only a smaller blocksize could be negotiated.

[Core - CoAP - Attacks](https://www.ietf.org/archive/id/draft-mattsson-core-coap-attacks-00.txt)

[Core - CoAP - Attacks, related github project](https://github.com/EricssonResearch/coap-actuators)

[John Mattsson, core-email-list, Core - CoAP - Attacks, announcement with additional reference links](https://mailarchive.ietf.org/arch/msg/core/uDhzskRtnxu4-kL1aRubeeV6d1U/)

The references seems to refer to the same threat. FMPOV a good one is [NETSCOUT, CoAP Attacks In The Wild](https://www.netscout.com/blog/asert/coap-attacks-wild). In sum, this is the same information as the "the coap protocol is the next big thing for ddos attacks" above. 

[NETSCOUT, Datagram Transport Layer Security (D/TLS) Reflection/Amplification DDoS Attack Mitigation Recommendations](https://www.netscout.com/blog/asert/datagram-transport-layer-security-dtls-reflectionamplification)

[NETSCOUT, DDoS Attack Vectors Live or Die](https://www.netscout.com/blog/asert/ddos-attack-vectors-live-or-die)

[RFC 7457 - Summarizing Known Attacks on Transport Layer Security (TLS) and Datagram TLS (DTLS)](https://tools.ietf.org/html/rfc7457)

[Lucky 13, 2013 - Slides](https://www.ietf.org/proceedings/89/slides/slides-89-irtfopen-1.pdf)

[Lucky 13, 2013 - Details and Mitigation](http://www.ieee-security.org/TC/SP2013/papers/4977a526.pdf)

[Lucky 13, 2018 - Pseudo Constant Time Implementations of TLS Are Only Pseudo Secure](https://eprint.iacr.org/2018/747.pdf)

[Plaintext-Recovery Attacks Against Datagram TLS](https://www.isg.rhul.ac.uk/~kp/dtls.pdf)

Lucky 13 affects both TLS and DTLS. 

Generally, such a timing side-channel attack requires the processing time of crypto functions.
Using java makes it much harder to get such timing signals with a  useful quality. Especially,
if executed in a multi-core/multi-processor platform as common for servers the times vary from
run to run a lot. If the server is used for communication with other peers, also common for CoAP,
useful timing signals will be even harder. Using resilient cipher suites helps also to overcome
that threat.

For lucky 13, that means use CCM or GCM variants instead of the CBC.

[This POODLE Bites: Exploiting The SSL 3.0 Fallback](https://www.openssl.org/~bodo/ssl-poodle.pdf)

## Security - General

[Netscout - DDoS](https://www.netscout.com/what-is-ddos)

## Robustness

[Robustness Testing of CoAP Server-side Implementations](https://pdfs.semanticscholar.org/487b/7a45bc5962fd2cdf65da2caa05fcaef64591.pdf)

I'm not sure, what "californium-pt" is. The test seems to use californium 1.0.x.
Running californium's plugtest server (2.0.x) now for more than a year in a public [sandbox](coap://californium.eclipse.org), I'm not aware, that it crashes. 

[Exploring the Possibilities of Robustness Testing CoAP Implementations Using Evolutionary Fuzzing](http://www.nada.kth.se/~ann/exjobb/fredrik_liljedahl.pdf)

That test didn't cover californium.

[DTLS Fuzzer](https://github.com/assist-project/dtls-fuzzer/)

Use it, and report your findings.

## Research Sites - Current Scans

[Shodan](https://www.shodan.io/search?query=coap)

Very popular IoT search engine. Free and advanced plans. Offers APIs for automated usage.

[Shadowserver - CoAP Report](https://www.shadowserver.org/news/accessible-coap-report-scanning-for-exposed-constrained-application-protocol-services/)

[Shadowserver - CoAP Scan](https://dashboard.shadowserver.org/statistics/combined/map/?map_type=std&day=2023-05-01&source=scan%2Bscan6&tag=coap&geo=all&data_set=count&scale=log).

### Own basic research

The tests are done by sending a GET request to all public IPv4 addresses at port 5683 to check for CoAP servers. If a response is received back the server is counted and the size of the response  is accumulated in a statistic. Additionally a `ClientHello` is sent to all public IPv4 addresses at port 5684 to check for DTLS servers. If a `HelloVerifyRequest` or `ServerHello` is received back, then the server is counted.

(End of December 2021)
```
dtls: 1330
coap: 317509

avg.: 338.17, 5%: 7, 10%: 7, 50%: 143, 75%: 519, 90%: 983, 95%: 991, max.: 2029
```

The average response size is 338 bytes, the median is 143 bytes. The ratio of 1330 to 317509 is about 4%%

(End of January 2022)

```
dtls: 1443
coap: 344121

avg.: 341.01, 5%: 7, 10%: 7, 50%: 143, 75%: 519, 90%: 767, 95%: 991, max.: 2029
```

(End of February 2022)

```
dtls: 1436
coap: 351413

avg.: 345.15, 5%: 7, 10%: 7, 50%: 143, 75%: 519, 90%: 983, 95%: 991, max.: 2029
```

(End of March 2022)

```
dtls: 1521
coap: 352920

avg.: 347.99, 5%: 7, 10%: 7, 50%: 143, 75%: 519, 90%: 983, 95%: 991, max.: 2029
```

(End of April 2022)

```
dtls: 1496
coap: 325196

avg.: 350.38, 5%: 7, 10%: 7, 50%: 143, 75%: 519, 90%: 991, 95%: 991, max.: 2029
```

(End of May 2022)

```
dtls: 1536
coap: 320223

avg.: 338.66, 5%: 7, 10%: 7, 50%: 143, 75%: 519, 90%: 983, 95%: 991, max.: 2029
```

(End of June 2022)

```
dtls: 1518
coap: 311156

avg.: 332.93, 5%: 7, 10%: 7, 50%: 143, 75%: 519, 90%: 575, 95%: 991, max.: 2029
```
