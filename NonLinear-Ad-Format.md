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

**Video Player Implementation Note**
> In order to ensure that the video player can display at least one NonLinear creative, multiple `<NonLinear>` elements may be provided, each containing a different resource file. The video player should poll each `<NonLinear>` element to determine which creative is offered in a format the video player can support.

## Other NonLinear Elements
The following elements are available under the `<NonLinear>` element:
* NonLinearClickThrough: provides a URL to an advertiser-related page when the user clicks the ad; only necessary for static resource files that lack technology to provide a clickthrough
* NonLinearClickTracking: in an InLine, NonLinear creative, this element is used to track NonLinear clickthroughs in cases where the creative handles the clickthrough, such as when an API like VPAID is used
* AdParameters: used to pass information to the creative unit; includes the attribute xmlEncoded that is a Boolean value for identifying whether the `<AdParameters>` value is xml encoded.

**General Implementation Note**
> The `<TrackingEvents>` element for NonLinear creative is provided under the `<NonLinearAds>` element, not the nested `<NonLinear>` element.