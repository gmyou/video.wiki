# NonLinear Ad Format
선형 광고와 달리 NonLinear Ad ( "오버레이"라고도 함)는 동영상 콘텐츠를 방해하지 않습니다. 일반적으로 비디오 내용 표시 영역의 아래쪽을 따라 비디오 내용이 재생되는 동안 표시됩니다. 하나 이상의 <NonLinear> 광고는 '<NonLinearAds>'요소 내에 포함될 수 있습니다. 비선형 광고의 구조는 다음 다이어그램에 설명되어 있습니다.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.4.png?raw=true)

## NonLinear Resource Elements
각각의 <NonLinear> 요소는 <StaticResource>, <IFrameResource> 또는 <HTMLResource> 중 하나 일 수있는 하나 이상의 자원 요소를 가질 수 있습니다. 각 리소스 요소는 표시 할 광고 소재 파일에 CDATA- 포장 URI를 제공하고이를 전달하는 데 사용 된 미디어 유형을 설명합니다. 이러한 리소스 유형은 다음과 같습니다.

* **StaticResource**: creativeType에 대한 속성을 사용하여 광고 소재 리소스 플랫폼을 식별하는 비 -HTML 소재를 설명합니다. 동영상 플레이어는 creativeType 정보를 사용하여 리소스를 표시하는 방법을 결정합니다.:
  * **Image/gif, image/jpeg, image/png**: displayed using the HTML tag `<img>` and the resource URI as the src attribute.
  * **Application/x-javascript**: displayed using the HTML tag `<script>` and the resource URI as the src attribute.
  * **application/x-shockwave-flash**: displayed using a FlashTM player
* **IFrameResource**: Describes a resource that is an HTML page that can be displayed within an
Iframe on the publisher’s page.
* **HTMLResource**: Describes a “snippet” of HTML code to be inserted directly within the publisher’s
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

