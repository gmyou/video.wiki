## Other Companion Elements
The following elements are optional under the <Companion> element:
* **AltText**: used to provide an image description that displays when a user mouses over the Companion creative
* **CompanionClickThrough**: provides a URL to an advertiser-related page when the user clicks the ad; only necessary for static resource files that lack technology to provide a clickthrough
* **CompanionClickTracking**: used to track Companion clickthroughs
* **TrackingEvents**: a container for the <Tracking> element used to track defined metrics defined by
the event attribute
* **AdParameters**: used to pass information to the creative unit; includes the attribute xmlEncoded
that is a Boolean value for identifying whether the <AdParameters> value is xml encoded.

## The “required” Attribute for CompanionAds
VAST 3.0에서 '<CompanionAds>'요소의 필수 속성은 여러 컴패니언이 제공 될 때 표시 할 컴패니언 광고 소재와 컴패니언 광고 소재없이 광고를 표시 할 수 있는지 여부에 대한 정보를 제공합니다. required 값은 all, any 또는 none의 세 가지 값 중 하나 일 수 있습니다.
The expected behavior for displaying Companion ads depends on the following values:

* **all**: the video player must attempt to display the contents for all `<Companion>` elements provided; if all Companion creative cannot be displayed, the Ad should be disregarded and the ad server should be notified using the `<Error>` element
* **any**: the video player must attempt to display content from at least one of the `<Companion>` elements provided (i.e. display the one with dimensions that best fit the page); if none of the Companion creative can be displayed, the Ad should be disregarded and the ad server should be notified using the `<Error>` element
* none: the video player may choose to not display any of the Companion creative, but is not restricted from doing so; the ad server may use this option when the advertiser prefers that the master ad be displayed with or without the Companion creative

제공되지 않으면 비디오 플레이어는`<Companion> '요소 중 하나 또는 모두의 내용을 표시하도록 선택할 수 있습니다. 컴패니언이 표시되는 모든 경우에 동영상 플레이어는 선형 또는 비선형 마스터 소재와 동시에 컴패니언 광고 소재를 표시해야합니다.

## Companion Attributes
The following attributes are available for the `<Companion>` element. Required attributes:

* **width**: (required) the pixel width of the placement slot for which the creative is intended
* **height**: (required) the pixel height of the placement slot for which the creative is intended

각`<Companion> '요소는 width와 height 속성을 사용하여 의도 된 디스플레이 배치 치수를 픽셀 단위로 지정해야합니다. 이러한 측정 기준은 타겟팅 된 페이지에서 게재 위치의 크기를 반영해야하므로 동영상 플레이어가이를 사용하여 컴패니언을 페이지의 올바른 광고 위치에 일치시킬 수 있습니다.

아래에 설명 된 선택적 assetWidth 및 assetHeight 속성을 사용하여 광고 소재 애셋의 픽셀 크기를 제공 할 수 있습니다. 실제 리소스의 크기는 권장되는 배치 치수와 약간 다를 수 있지만 변형은 권장하지 않습니다.

Optional attributes:

* **id**: an optional identifier for the creative
* **assetWidth**: the pixel width of the creative
* **assetHeight**: the pixel height of the creative
* **expandedWidth**: the maximum pixel width of the creative in its expanded state
* **expandedHeight**: the maximum pixel height of the creative in its expanded state
* **apiFramework**: the API necessary to communicate with the creative if available
* **adSlotID**: used to identify desired placement on a publisher’s page; values to be used should be
discussed between publishers and advertisers
* **required**: a value of either “all,” “any,” or “none” identifying whether (and how many) of the
companion creative should be displayed with the ad (see section 2.3.3.4 for details)

## The Optional adSlotID Attribute for `<Companion>`
광고주와 게시자는 adSlotID 속성을 사용하여 컴패니언 광고 소재를 게시자 페이지에 예약 된 적절한 게재 위치 영역과 일치시킬 수 있습니다. 이 속성 값은 아직 결정되지 않았습니다. 광고 서버에서 반환 한 값이 동영상 플레이어에서 제공 한 값과 일치하고 크기가 호환 가능한 경우 동영상 플레이어는 광고 서버의 제안을 존중해야합니다.

## Tracking Details
A `<Companion>` element many contain the `<TrackingEvents>`, `<CompanionClickThrough>` or `<CompanionClickTracking>` or '<CompanionClickTracking>' elements, as represented int the following diagram.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.3.7.png?raw=true)

'<TrackingEvents>'요소에는 하나 이상의 '<Tracking>'요소가 포함될 수 있지만 각 컴패니언에서 추적 할 수있는 이벤트는`creativeView` 이벤트뿐입니다. `creativeView` 이벤트는 컴패니언 광고 소재가 표시되었는지 여부를 추적합니다. 노출은 광고에 대해 계산되며 컴패니언은 광고의 한 부분 일 뿐이므로이보기는 노출로 계산되지 않습니다.

'<CompanionClickThrough>'요소는 자신의 클릭 연결을 제공 할 수없는 정적 리소스에 대한 클릭 연결을 가능하게하기 위해 제공됩니다.

'<CompanionClickTracking>'요소는 소재가 VPAID와 같은 대화 형 API를 사용하여 클릭 연결을 처리 할 때 컴패니언 광고 소재의 클릭 수를 추적하는 데 사용됩니다.

See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

구현 된 모든 추적 이벤트와 마찬가지로 동영상 플레이어는 제공되는 추적 URI에 요청을 보내야합니다. 여러 개의 'creativeView'추적 이벤트가 제공되면 동영상 플레이어는 동시에 제공되거나 가능한 한 가까운 시간에 제공되는 각 이벤트에 대한 요청을 보내야합니다. 모든 'creativeView'추적 이벤트에 대한 요청 전송에 지연이 발생하면 참여 광고 서버에 대해 계산 불일치가 발생할 수 있습니다.

**Ad Server Implementation Note**
 
> '<CompanionClickThrough>'요소는 'StaticResource> 인 컴패니언 광고 소재의 클릭 연결을 활성화하기 위해 제공됩니다. '<IFrameResource>'및 '<HTMLResource>'에 제공된 크리 에이 티브 리소스는 자체 클릭 연결을 제공 할 수 있습니다.