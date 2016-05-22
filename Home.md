# Web Annotation API 

This is an API for annotations in accordance with the Web Annotation Specification (see below). We expect to support a variety of annotations, validate them, store an maintain them.

## Specifications

### Web Annotation

the following were released on May 31 2016, there may be changes. Several non-normative parts. But, reflects lots of hard work going on for a long time. So, worth pursuing. Such is life on the leading edge :)
- [Web Annotaiton Protocol (latest version)](http://www.w3.org/TR/2016/WD-annotation-protocol-20160331/)  
- [Web Annotation Data Model](http://www.w3.org/TR/2016/WD-annotation-model-20160331/) 
- [Web Annotation Vocabularly](https://www.w3.org/TR/2016/WD-annotation-vocab-20160331/)

### Linked Data Platorm (LDP)

LDP is pretty stable with existing implementations. We should find some decent Python implementation. Relevant spec:
- [LDP Primer](https://www.w3.org/TR/ldp-primer/)

## Example Annotations

* [http://mitan.in/bcp/raika/](Raika BCP) annotations (The following were manually created by Dinesh and Emrah)

[raika-annos1](https://jants.cloudant.com/dashboard.html#/database/annos/raika-annos1)
[raikaannos2-1](https://jants.cloudant.com/dashboard.html#/database/annos/raikaannos2-1)
[raikas-annos3-1](https://jants.cloudant.com/dashboard.html#/database/annos/raikas-annos3-1)
[raikas-annos3-2](https://jants.cloudant.com/dashboard.html#/database/annos/raikas-annos3-2)
[raikas-annos3-3](https://jants.cloudant.com/dashboard.html#/database/annos/raikas-annos3-3)
[raikas-annos3-4](https://jants.cloudant.com/dashboard.html#/database/annos/raikas-annos3-4)

**Note** Must be logged in to DB to see them.

## Related Work

All kinds of implementations of annotations, LDP, annotation containers.... 

* [Big Blue Hat's Web Annotation Store ](https://github.com/BigBlueHat/ldp-on-couchdb) - This is based on LDP implementation for Cloudant. It is not not up to date according the the newly published Web Annotation Spec (see above). But, it gives insight.
* [Glutton: An asyncio impartial implementation of LDP in python3 ](https://github.com/CommonsDev/glutton)

On Wikipedia: [LDP Implementations on Wikipedia](https://www.w3.org/wiki/LDP_Implementations)
