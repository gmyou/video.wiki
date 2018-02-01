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
 
> 비디오 플레이어가 적어도 하나의 NonLinear 크리에이티브를 표시 할 수 있도록, 각각 다른 리소스 파일을 포함하는 여러 개의 <NonLinear> 요소가 제공 될 수 있습니다. 동영상 플레이어는 각 '<NonLinear>'요소를 폴링하여 동영상 플레이어가 지원할 수있는 형식으로 제공되는 소재를 결정해야합니다.


## Other NonLinear Elements
The following elements are available under the `<NonLinear>` element:

* **NonLinearClickThrough**: provides a URL to an advertiser-related page when the user clicks the ad; only necessary for static resource files that lack technology to provide a clickthrough
* **NonLinearClickTracking**: in an InLine, NonLinear creative, this element is used to track NonLinear clickthroughs in cases where the creative handles the clickthrough, such as when an API like VPAID is used
* **AdParameters**: used to pass information to the creative unit; includes the attribute xmlEncoded that is a Boolean value for identifying whether the `<AdParameters>` value is xml encoded.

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
VAST는 미디어 파일이 "실행 파일"인 경우를 지원합니다. 즉, 런타임 환경에서 실행해야하는 코드입니다. 광고 서버는 특정 VAST 기능을 활용하여 맞춤 상호 작용 기능 또는 맞춤 추적 기능으로 광고 소재를 지정할 수 있습니다. 예를 들어, SWF 파일은 Flash Player에서 실행됩니다. JavaScript 파일은 웹 브라우저에서 실행됩니다. 대부분의 경우 creativeType 특성은 동영상 플레이어에 대한 실행 파일 기술을 식별하여 기술이 지원되는 경우 동영상 플레이어가 미디어 파일을 실행할 수 있도록합니다.

경우에 따라 VAST 응답을 사용하여 VPAID API 또는 일부 다른 API를 사용하여 실행되는 파일을 전송하여 동영상 플레이어와 동적으로 통신 할 수 있습니다. apiFramework 속성은 이러한 경우에 사용되는 API를 지정하는 데 사용될 수 있습니다. VPAID에 대한 자세한 내용은 http://iab.net/vpaid를 참조하십시오.

다른 경우에는 광고 게재 시스템에서 VAST를 사용하여 미디어 파일로 데이터를 전송할 수 있습니다. 예를 들어, 광고 서버는 게재되는 플랫폼, 대화 할 서버 또는 표시 할 광고 소재에 대해 미디어 파일에 알리고 싶어 할 수 있습니다. 이 경우 광고 서버는 실행 가능한 미디어 파일이 검색 할 수 있도록 CDATA 블록에 정보를 래핑하는 <AdParameters> 요소를 포함 할 수 있습니다. AdParameters 정보를 실행 가능한 미디어 파일에 전달하는 정확한 메커니즘은 유연하며 사용되는 API 프레임 워크에 따라 다릅니다.

VAST 응답을 사용하여 VPAID 광고 단위를 게재하는 경우 현재 '<AdParameters>'요소 만 VAST 응답의 정보를 VPAID 객체로 전달할 수있는 유일한 방법입니다. 다른 메커니즘은 제공되지 않습니다.
