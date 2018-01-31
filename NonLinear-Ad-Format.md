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