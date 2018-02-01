# Migration from VAST 2.0 to 3.0

The intent of this section is to provide guidance to video player and ad server providers on how to handle the migration from VAST 2.0 to VAST 3.0, including what to do or expect when the industry includes a mix of 2.0 and 3.0 capable technologies. For example:

**Advertisers/ad technology vendors:**

* VAST 2.0 ads should continue to run across ad networks and player technologies. The ad networks and players are required to be backward compatible with VAST 2.0 as they add support for VAST 3.0.
* All new ad investments should be based on VAST 3.0, even if the new functionality provided in VAST 3.0 is not required. While IAB provides no recommended time period for VAST 2.0 backward compatibility, over time the industry will eventually stop supporting VAST 2.0.
* VAST 3.0-based ads may run on VAST 2.0 networks and players, provided that video players and networks don’t have a strict version match policy. Only VAST 2.0 functionality in a VAST 3.0 response can be supported.
* If VAST 3.0 responses include new functionality, one of the following steps must be taken:
  * Negotiate and implement a mechanism to ensure that VAST3.0 ads are only served using
VAST 3.0-capable ad networks into VAST 3.0-capable player.
  * Design VAST ads to offer a creative that can render well in a VAST2.0 video player,
expecting that all VAST 3.0 specific functionality will be ignored. Prepare to handle any performance, metric, or other discrepancies caused by a mix of VAST 3.0 and VAST 2.0 implementations.

**Ad servers/networks:**

* Ad networks that add support for VAST 3.0 should also continue to support VAST 2.0.
* Ad network that supports VAST 2.0 and do not immediately plan to add support for VAST 3.0 should
modify systems to recognize a version check that returns “3.0” and allow these responses to be served.
Support for any other VAST 3.0 functionality is not necessary.
* If asked for a specific version of the ad XML, the network server can decide whether to only serve the
ads which were originally booked with the matching ad XML version or map the other version to the version asked for by the player. For example:
  * If the publisher player asks for only VAST 2.0, the network can restrict the ads election to the ads that were booked with VAST 2.0. Alternately, the ad network can select a VAST 3.0 but will have to map (with loss of functionality) the XML to VAST 2.0 before sending the response.
The ad network can choose to do the mapping offline, and book both VAST 2.0 and VAST 3.0
versions of the ad XML, or do the mapping at serve time.
  * Similarly, if the publisher player asks for only VAST 3.0, the network can restrict the ad
selection to the ads that were booked with VAST 3.0. Alternately, the ad network can select a
VAST 2.0 but will have to map the XML to VAST 3.0 before sending the response.
* The exact mechanism by which an ad network exposes the ability to ask for a specific VAST XML
version by the player is out of scope of this document.

**Video Players:**

* Video players that add support for VAST 3.0 should also support VAST 2.0.
* Video players that support VAST 2.0 and do not immediately plan to add support for VAST 3.0 should
do one of the following:
  * Negotiate with ad network(s) to make ensure that you only receive VAST 2.0 responses. This
may or may not require change to the player code.
  * Test your player to make sure that it can accept VAST 3.0 ads and render them at theVAST
2.0 functionality level.
