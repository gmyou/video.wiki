# Supporting Other Initiatives in VAST

The IAB has produced other guidelines that simplify ad technology and operations. Some guidelines like the Video Ad Measurement Guidelines or the Digital Video Ad Format and Best Practices Guidelines work together with VAST and are an integral part of improving the video advertising experience and operations. Some guidelines operate independently of VAST but may enhance VAST functionality or may need VAST support to function appropriately.

Currently, two IAB guidelines fall under this list:

* Video Multi-Ad Playlist (VMAP): A set of guidelines that enhances VAST to afford an ad server some control over the inventory served to the video player IF the ad-serving party has entered into an agreement with the video player publisher to do so. Such situations are common in entertainment programming where the ad-serving party may produce or own rights to the video entertainment content. A publisher may also use VMAP to program ad breaks within the video content.
* Impression Exchange Solution (IES): A set of guidelines that applies to digital advertising in general. IES enables alignment on impression counts between publisher and advertiser, reducing discrepancy resolution time so that technical ad serving parties can all get paid faster. Implementing IES involves maintaining a distinct ID throughout the ad-serving supply chain. For IES to be successful in organizations that support it, VAST operations must ensure the integrity of the IES ID.

The following sections provide details to consider when also working with one of the initiatives listed above.

## Implementing Playlists with VMAP

The IAB Video Multiple Ads Playlist (VMAP) specification enables control of ad inventory for parties who may either own or distribute content but don’t control the video player. A video player owner may also use VMAP to program ad breaks within the content. VAST can supply the ads but cannot specify where in the content the ads should play or which ads and how many should play in a specified ad spot.

Using VMAP ad breaks can be defined at specific times within the content timeline. Ad breaks can specify which type of ads and how many can play in an ad break.

VMAP is an IAB specification that is supported independently of VAST. However, VMAP was designed to support VAST responses as part of the playlists specified with VMAP.

In general, VAST alone is sufficient for serving video ads when:

* The ad serving party is denied control or doesn’t need control over the timing of ads within the video content.

VMAP should be considered when:

* The ad serving party is granted control of ad inventory within the content. Typically, this party also owns or produces the content but doesn’t control the video player.
* The ad serving party is allowed to prescribe the structure of the ad inventory within the content, including the number and placement of ad opportunities, the number of ads per break, the type of ads allowed, etc.
* The ad serving party cannot control the structure for inventory but is allowed to prescribe how the inventory is to be used such as when allocating ad opportunity placement to specific advertisers.
* The publisher would like to use a more standard method for programming ad breaks rather than use its own proprietary code.

Other uses for VMAP are plausible. Please collaborate with vendors and partners to determine when VMAP may be suited to specific business needs.

When VAST ads are served to ad breaks in a VMAP response to a playlist request, ad-serving parties should consider formatting their VAST ad tags accordingly. For example, a VAST ad Pod allows for a NonLinear ad to be served along with the last Linear ad in the Pod, but serving a NonLinear ad after an Ad Pod is handled more gracefully using VMAP by including a stand-alone NonLinear ad that can be served in a VMAP ad break following an ad break specified for Ad Pods.

For more information on VMAP, please visit http://www.iab.net/vsuite/vmap.

## VAST and the Impression Exchange Solution (IES)

The IAB Impression Exchange Solution (IES) provides guidance that enables automated discrepancy discovery during a live campaign. The result is alignment on impression counts between publishers and agency ad servers or other vendor ad servers, reduced discrepancy resolution time, and prompt receipt of payment.
Implementing the IES involves using a unique ID that the publisher appends to ad serving tags implemented on publisher web pages. This unique ID is associated with impressions and clicks and helps publishers troubleshoot any discrepancies with ad serving systems.

In order for IES to truly benefit publishers and the industry as a whole, this unique IES ID must be maintained in the ad serving URI as it circulates the system.

Publishers and ad serving parties in the video chain supply should work together with their vendors and partners to ensure the IES ID is maintained in the VAST responses used to serve video ads. Specifically, involved parties should identify the name-value pair in a tracking URI used to identify the IES ID so that supporting parties can look for this value in their systems and ensure they stay intact.

For more information on the Impression Exchange Solution, please visit http://www.iab.net/guidelines/ies.

