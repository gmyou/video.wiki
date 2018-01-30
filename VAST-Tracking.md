VAST 형식으로 게재 된 광고를 추적하는 작업은 VAST 응답의 여러 수준에서 VAST 추적 요소 모음을 사용하여 수행됩니다. 이러한 추적 요소에는 VAST 응답을 보낸 광고 서버의 리소스 파일 또는 위치에 대한 URI가 각각 포함됩니다. 리소스 파일은 대개 1x1 투명 픽셀 이미지 (즉, 추적 픽셀)이며 호출 될 때 해당 추적 픽셀에 특정한 이벤트를 기록합니다.

**Video Player Note**
> 동영상 플레이어는 VAST 광고 응답을 실행하는 동안 적절한 시간에 추적 픽셀을 요청해야합니다.

대부분의 추적 요소는 광고 서버에 포함시키기위한 선택 사항이지만, 포함되어있는 경우 동영상 플레이어는 적절한 시간에 제공된 URI에서 리소스 파일을 요청해야합니다. 광고주와 게시자는 청구서 발송, 캠페인 효율성, 시장 분석 및 기타 중요한 비즈니스 인텔리전스 및 회계에 대한 정확한 추적 기록에 의존합니다. 업계 전반에 걸친 좋은 추적 관행은 디지털 비디오 광고의 성공과 성장에 중요합니다.

**Note**
> 동영상 플레이어는 추적 요소에 제공된 URI로 요청을 보내야합니다. 그러나 동영상 플레이어는 반환 된 응답을 처리 할 필요가 없습니다. 응답은 이벤트를 확인하고 HTTP 프로토콜을 준수하기위한 것입니다. 이 응답은 일반적으로 응답 본문에 1x1 픽셀 이미지가 포함 된 200입니다 (응답은 다른 유형이 될 수 있음).

## Summary of VAST Tracking Elements
다음 VAST 추적 요소 목록에는 VAST의 각 수준에서 제공되는 추적 옵션이 요약되어 있습니다.

* `<VAST>` Tracking Elements
    * `<Error>` contains a URI to a tracking resource that the video player should request upon receiving a “no ad” response
* `<InLine>` and `<Wrapper>` Tracking Elements
    * `<Error>` contains a URI to a tracking resource that the video player should request if for some reason the InLine ad could not be served
    * `<Impression>` contains a URI to a tracking resource that the video player should request when the ad 
    * “impression” metric should be counted, typically when the first frame of the InLine ad is displayed to the user
* `<Linear>` Tracking Elements
    *  `<TrackingEvents>` a container for the elements of the following type:
        * `<Tracking>` contains a URI to a tracking resource that the video player should request when
a specific named event occurs during the playback of the Linear creative (the event name is passed as an attribute of this element); the server can use requests to this URL for tracking metrics associated with specified events
    * `<VideoClicks>` a container for elements of the following types:
        * `<ClickThrough>` contains a URI to a page that the video player should request and display
in a Web browser window when the user clicks within the video frame while the Linear ad is played (known as the “clickthrough” or “landing page” URI); the server can also use requests to this URI for tracking the “clickthrough” metric
        * `<ClickTracking>` contains a URI to a location or file that the video player should request when the user clicks within the video frame while the Linear ad is played; the server can also use requests to this URI for tracking the “clickthrough” metric
        * `<CustomClick>` contains a URI to a location or file that the video player should request when the user clicks on a particular button, link, or other call to action associated with the Linear ad during its playback, but which does not open a new page in a Web browser window; the ClickThrough and CustomClick URLs should never be requested at the same time (i.e. for the same click)
    * `<IconClicks>` a container in the Icons/Icon element for elements of the following types:
        * `<IconClickThrough>` contains a URI for a Webpage that the video player should open in
a Web browser window when the user clicks on the Icon creative that is displayed in
association with the ad; may also be used to track the click
        * `<IconClickTracking>` contains a URI to a location or file that the video player should
request when the user clicks on the Icon creative
    * `<IconViewTracking>` contains a URI to a location or file that the video player should request when
the Icons/Icon creative is displayed to the user
<Companion> Tracking Elements (See Section 2.2.5.2 for more information)
    * `<CompanionClickThrough>` contains a URI for a Webpage that the video player should open in a Web browser window when the user clicks on the companion creative; URI may also be used to track the clickthrough
    * `<CompanionClickTracking>` contains a URI to a location or file that the video player should request when the user clicks on the companion creative; used to track the clickthrough for InLine creative when the creative handles the click; in a Wrapper Ad the URI is used to track clickthroughs for the InLine response that results after the Wrapper
* `< NonLinearAds>` Tracking Elements
    * `<TrackingEvents>` a container for elements of the following type:
        * <Tracking> contains a URI to a location or file that the video player should request when a
specific named event occurs during the playback of the Nonlinear creative (the event name is passed as an attribute of this element); the server can use requests to this URL for tracking metrics associated with these events
* `< NonLinear>` Tracking Elements (See Section 2.2.5.2 for more information)
    * `<NonLinearClickThrough>` contains a URI for a Webpage that the video player should open in
a Web browser window when the user clicks on the Nonlinear creative
    * `<NonLinearClickTracking>` contains a URI to a location or file that the video player should
request when the user clicks on the Nonlinear creative; used to track an InLine clickthrough when the creative handles the click; in a Wrapper Ad the URI is used to track clickthroughs for the InLine response that results after the Wrapper

All tracking elements are available in both the InLine and Wrapper formats EXCEPT for the `<Error>` element at the `<VAST>` level since it is only used when an InLine response is not returned.