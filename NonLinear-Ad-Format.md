# NonLinear Ad Format
Unlike the Linear Ad, the NonLinear Ad (also called an “overlay”) does not interrupt the video content; it is displayed while the video content is playing, usually along the bottom of the video content display area. One or more `<NonLinear>` ads maybe included within a `<NonLinearAds>` element. The structure of a NonLinear Ad is illustrated in the following diagram:

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.4.png?raw=true)

## NonLinear Resource Elements
Each `<NonLinear>` element may have one or more resource elements that may be one of: `<StaticResource>`, `<IFrameResource>` or `<HTMLResource>`. Each resource element provides a CDATA-wrapped URI to the creative file to be displayed and describes the type of media used to deliver it. These resource types are described below:

* StaticResource: Describes non-html creative where an attribute for creativeType is used to identify the creative resource platform. The video player uses the creativeType information to determine how to display the resource:
  * Image/gif, image/jpeg, image/png: displayed using the HTML tag `<img>` and the resource URI as the src attribute.
  * Application/x-javascript: displayed using the HTML tag `<script>` and the resource URI as the src attribute.
  * application/x-shockwave-flash: displayed using a FlashTM player
* IFrameResource: Describes a resource that is an HTML page that can be displayed within an
Iframe on the publisher’s page.
* HTMLResource: Describes a “snippet” of HTML code to be inserted directly within the publisher’s
HTML page code.

**Video Player Implementation Note**
 
> In order to ensure that the video player can display at least one NonLinear creative, multiple `<NonLinear>` elements may be provided, each containing a different resource file. The video player should poll each `<NonLinear>` element to determine which creative is offered in a format the video player can support.


## Other NonLinear Elements
The following elements are available under the `<NonLinear>` element:

* NonLinearClickThrough: provides a URL to an advertiser-related page when the user clicks the ad; only necessary for static resource files that lack technology to provide a clickthrough
* NonLinearClickTracking: in an InLine, NonLinear creative, this element is used to track NonLinear clickthroughs in cases where the creative handles the clickthrough, such as when an API like VPAID is used
* AdParameters: used to pass information to the creative unit; includes the attribute xmlEncoded that is a Boolean value for identifying whether the `<AdParameters>` value is xml encoded.

**General Implementation Note**
> The `<TrackingEvents>` element for NonLinear creative is provided under the `<NonLinearAds>` element, not the nested `<NonLinear>` element.

## NonLinear Attributes
The following attributes are available for the `<NonLinear>` element. Required attributes:
* **width**: (required) the pixel width of the placement slot for which the creative is intended
* **height**: (required) the pixel height of the placement slot for which the creative is intended

Optional attributes:
* **id**: an optional identifier for the creative
* **expandedWidth**: the maximum width in pixels of the creative in its expanded state
* **expandedHeight**: the maximum height in pixels of the creative in its expanded state
* **scalable**: a Boolean value that identifies whether the creative can scale to new dimensions relative to
the video player when the video player is resized
* **maintainAspectRatio**: a Boolean value the identifies whether the aspect ratio of the creative should
be maintained when it is scaled to new dimensions as the video player is resized
* **minSuggestedDuration**: the minimum suggested duration that the creative should be displayed;
duration is in the format HH:MM:SS.mmm (where .mmm is in milliseconds and is optional)
* **apiFramework**: the API necessary to communicate with the creative if available

## Executable Media Files
VAST supports the case where the media file is an “executable file.” In other words, it is code that must be executed in a runtime environment. Ad servers can take advantage of certain VAST features to specify creative with custom interactivity, or with custom tracking behavior. For example, a SWF file executes in the Flash Player. A JavaScript file executes in a web browser. In most cases the creativeType attribute identifies the executable file technology to the video player, enabling the video player to execute the media file if the technology is supported.

In some cases, a VAST response may be used to send a file that executes using the VPAID API or some other API to communicate dynamically with the video player. The apiFramework attribute can be used to specify an API used in such cases. Please see http://iab.net/vpaid for more information about VPAID.

In other cases, an ad serving system may want to send data to the media file using VAST. For example, the ad server may want to tell the media file something about the platform to which it’s being served, what server to talk to, or even what creative to display. In this case, the ad server can include an `<AdParameters>` element that wraps information in a CDATA block for the executable media file to retrieve. The precise mechanism for passing the AdParameters information to the executable media file is flexible and depends on the API framework that is used.

When a VAST response is used to serve a VPAID ad unit, the `<AdParameters>` element is currently the only way to pass information from the VAST response into the VPAID object; no other mechanism is provided.

## Tracking NonLinear Creative
A critical function of the video player, when requesting and displaying VAST ads from ad servers, is to send tracking information back to the ad server(s) exactly as specified in the VAST document. Failure to send accurate tracking data renders inconsistent results between video player and ad server counts.

The tracking element structure for a NonLinear creative is illustrated in a diagram under section 2.3.4. Note that `<TrackingEvents>` are offered at the same level as the `<NonLinear>` element. This structure means that tracking elements are potentially applied to multiple `<NonLinear>` elements. Typically, only one `<NonLinear>` element is chosen by the video player to display. The other `<NonLinear>` elements may be provided to offer multiple formats for the video player to choose from. However, if multiple `<NonLinear>` creative are displayed, the tracking events must be triggered when the associated event occurs in either or both NonLinear creative.