# Testing Protocols

Testing your VAST implementation is important for smooth operation and interoperability. This document makes every attempt to provide clear and complete explanations of what needs to be done to implement VAST. Checking details within this document is the first step to building VAST-compliant ad servers and video players.

IAB supports VAST 3.0 testing by listing industry-provided resources for test video players, sample VAST tags and a list of contacts for further support on its website at http://www.iab.net/vsuite.

## Testing Protocols for Video Players
Testing video players involves making sure that ads display correctly and all tracking elements are sent out properly. Running a sample VAST response through an industry-provided reference player, video publishers can compare results to those produced in their own video players.

However, industry-provided resources are only as good as what industry members supply.

If you would like to offer a test video player, contact adtechnology@iab.net and provide the following information:

* A URI to a player that accepts arbitrary VAST responses
* The VAST formats supported
* Video player types supported (AS3, HTML5, etc.)
* VAST-compliance status
In order to offer a reference player, you may need to meet some of the following criteria:
* Support all or most VAST Ad formats
* Support multiple Companion sizes and placements
* Offer messages to test users when impression and event tracking requests are sent
* Display helpful error messages


## Testing Protocols for Ad Servers
Ad servers need to ensure that their generated VAST XML is well formed and can be understood by a standard VAST player. Ad-serving organizations should validate generated VAST xml using the XSD provided at http://www.iab.net/vsuite/vast. An XSD validation tool is needed to run the validation using the IAB XSD file for VAST 3.0.

XSD validation can test the technical soundness of an XSD file, but a VAST response must also ensure that the guidelines provided in this document are respected.

Industry-provided video player testers are offered as a resource at http://www.iab.net/vsuite/vast. Reference VAST XML can also be found on the IAB resource page to see how other ad servers are
generating XML.

If you'd like to offer your VAST XML on the resource page, contact adtechnology@iab.net and provide the following information:

* A URI to your ad server which serves the VAST XML
* The VAST Ad format used
* The technology in which the creative can be played (AS3, HTML5, etc.)
* Your ad server’s VAST-compliance status

In order to offer sample VAST XML, you may need to meet some of the following criteria:

* VAST responses that are common or important in the industry
* An explanation of the expected results when the VAST response is executed successfully

