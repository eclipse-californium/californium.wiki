# Links to research information about CoAP and DTLS 1.2

## Performance analysis:

[Analysis of CoAP Implementations for Industrial Internet of Things: A Survey](https://www.researchgate.net/publication/317546381_Analysis_of_CoAP_Implementations_for_Industrial_Internet_of_Things_A_Survey)

It compares single request processing. 
The benefits from using californium comes with many clients at a moderate request rate each.

## Security:

["the coap protocol is the next big thing for ddos attacks"](https://www.zdnet.com/article/the-coap-protocol-is-the-next-big-thing-for-ddos-attacks/)

[The Fragility of Industrial IoT’s Data Backbone](https://documents.trendmicro.com/assets/white_papers/wp-the-fragility-of-industrial-IoTs-data-backbone.pdf?v1)

Using coap without encryption in the public internet is hopefully something very temporary.
The statements about using [RFC 7959 - Blockwise](https://tools.ietf.org/html/rfc7959) seems to be wrong, because a peer can not request larger blocks than the other peer offers. Only a smaller blocksize could be negotiated.

## Robustness:

[Robustness Testing of CoAP Server-side Implementations](https://pdfs.semanticscholar.org/487b/7a45bc5962fd2cdf65da2caa05fcaef64591.pdf)

I'm not sure, what "californium-pt" is. The test seems to use californium 1.0.x.
Running californium's plugtest server (2.0.x) now for more than a year in a public [sandbox](coap://californium.eclipse.org), I'm not aware, that it crashes. 

[Exploring the Possibilities of Robustness Testing CoAP Implementations Using Evolutionary Fuzzing](http://www.nada.kth.se/~ann/exjobb/fredrik_liljedahl.pdf)

That test didn't cover californium.