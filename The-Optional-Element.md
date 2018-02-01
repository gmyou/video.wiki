## The Optional <VideoClicks> Element
`<Linear>`요소에는 선택적으로 <VideoClick> 요소가 포함될 수 있습니다.이 요소는 광고가 표시되는 동안 사용자가 동영상 플레이어 프레임에서 직접 클릭 한 경우 동영상 플레이어가 수행해야 할 작업을 지정하는 데 사용됩니다. '<VideoClick>'요소가 제공되면 하나의 자식 요소 인 <ClickThrough> 요소를 포함하고 선택적으로 하나 이상의 자식 요소 인 <ClickTracking> 및 <CustomClick> 요소를 포함해야합니다. `<VideoClick> 요소와 그 중첩 된 요소의 구조는 아래 다이어그램에 나와 있습니다.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.1.6.png?raw=true)

`<ClickThrough> '요소는 미디어 파일이 자체적으로 제공 할 수없는 경우 미디어 파일에 대한 클릭 연결을 제공하는 데 사용됩니다. 제공된 클릭 연결 URI는 사용자가 광고를 클릭 할 때 새로운 웹 브라우저 창에서 동영상 플레이어를 열 때 사용됩니다. URI는 일반적으로 사용자를 광고주 사이트의 페이지로 리디렉션합니다.

선택적 '<ClickTracking>'요소는 광고 소재 파일이 클릭 연결을 처리 할 때 클릭률을 추적하는 데 사용되고 '<CustomClick>'요소는 선형 광고 소재의 다른 클릭 연결없는 클릭을 추적하는 데 사용됩니다.

**Video Player Implementation Note**
> `<ClickThrough>` 요소가 있는 경우 사용자가 동영상 소재를 클릭하면 웹 브라우저 창에서 중첩 된 URI를로드해야합니다.

`<Linear>`요소의 다른 선택적인 자식 요소는 실행 가능 광고 소재에 사용되는`<AdParameters>`요소와`<TrackingEvents>`요소입니다. The `<AdParameters>` element is described in section 2.3.1.9, and the `<TrackingEvents>` element is described in section 2.3.1.7.

## Tracking Linear Creative
광고 서버에서 VAST 광고를 요청하고 표시 할 때 동영상 플레이어의 중요한 기능은 VAST 문서에 지정된대로 정확하게 추적 정보를 광고 서버에 보냅니다. 정확한 추적 데이터를 보내지 않으면 비디오 플레이어와 광고 서버 수가 일치하지 않게됩니다.

선형 소재의 추적 정보는 <VideoClick> 및 <TrackingEvents> 요소 (두 요소 모두 '<Linear>'요소 바로 아래에 중첩 된 두 요소)로 지정됩니다. <VideoClick> 요소는 이전 섹션에서 설명합니다.

'<TrackingEvents>'요소는 하나 이상의 '<Tracking>'요소를 포함 할 수 있습니다. <Tracking> 요소에 대한 이벤트 속성은 광고 서버가 추적하려는 이벤트에 대한 개별 추적 URI를 포함 할 수있게합니다. 이벤트 속성은 부분적 VAST 응답의 다음 예에서 표시됩니다.

```xml
<TrackingEvents>
  <Tracking event=”firstQuartile”>
    <![CDATA[http://adserver.com/firstQuartilePixel.gif]>
  </Tracking>
</TrackingEvents>
```
해당하는 경우 동영상 플레이어는 선형 광고 소재 재생시 해당 이벤트가 발생하면 추적 URI에서 '<Tracking>'이벤트로 요청을 보내야합니다. 특정 이벤트에 대한 <Tracking> 요소가 제공되지 않으면 비디오 플레이어에 대한 어떠한 조치도 필요하지 않습니다.

**General Implementation Note** 
> VAST 3.0에서 제공되는 추적 이벤트 중 일부는 새롭고 2008 IAB 디지털 비디오 인스 트림 광고 통계 정의 문서에 정의 된 측정 항목에서 다루지 않습니다. 두 문서에 설명 된 측정 항목 간에는 충돌이 없어야하지만 VAST 3.0은 더 많은 추적 옵션을 제공하며 (이 문서의 출시 시점에) VAST 3.0에만 적용됩니다.

The `<Tracking>` event types are as follows:
* **creativeView**: not to be confused with an impression, this event indicates that an individual creative portion of the ad was viewed. An impression indicates the first frame of the ad was displayed; however an ad may be composed of multiple creative, or creative that only play on some platforms and not others. This event enables ad servers to track which ad creative are viewed, and therefore, which platforms are more common.
* **start**: this event is used to indicate that an individual creative within the ad was loaded and playback began. As with creativeView, this event is another way of tracking creative playback.
* **firstQuartile**: the creative played for at least 25% of the total duration.
* **midpoint**: the creative played for at least 50% of the total duration.
* **thirdQuartile**: the creative played for at least 75% of the duration.
* **complete**: The creative was played to the end at normal speed.
* **mute**: the user activated the mute control and muted the creative.
* **unmute**: the user activated the mute control and unmuted the creative.
* **pause**: the user clicked the pause control and stopped the creative.
* **rewind**: the user activated the rewind control to access a previous point in the creative timeline.
* **resume**: the user activated the resume control after the creative had been stopped or paused.
* ****fullscreen**: the user activated a control to extend the video player to the edges of the viewer’s
screen.
* ****exitFullscreen**: the user activated the control to reduce video player size to original dimensions.
* ****expand**: the user activated a control to expand the creative.
* ****collapse**: the user activated a control to reduce the creative to its original dimensions.
* ***acceptInvitationLinear**: the user activated a control that launched an additional portion of the creative. The name of this event distinguishes it from the existing “acceptInvitation” event described in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions, which defines the “acceptInivitation” metric as applying to non-linear ads only. The “acceptInvitationLinear” event extends the metric for use in Linear creative.
* ***closeLinear**: the user clicked the close button on the creative. The name of this event distinguishes it from the existing “close” event described in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions, which defines the “close” metric as applying to non-linear ads only. The “closeLinear” event extends the “close” event for use in Linear creative.
* ***skip**: the user activated a skip control to skip the creative, which is a different control than the one used to close the creative.
* ***progress**: the creative played for a duration at normal speed that is equal to or greater than the value provided in an additional attribute for offset. Offset values can be time in the format HH:MM:SS or HH:MM:SS.mmm or a percentage value in the format n%. Multiple progress events with different values can be used to track multiple progress points in the Linear creative timeline.

*Metrics introduced in VAST 3.0.

**2008 IAB 디지털 비디오 인스 트림 광고 측정 항목 정의에 설명 된 확장 및 축소 측정 항목은 동영상 플레이어 자체가 전체 화면으로 확장되어 전체 화면에서 원래 크기로 축소 된 시점을 추적하는 데 사용됩니다. 2008 년 가이드 라인을 준수하려면 이러한 지표를 적절히 사용해야합니다. VAST 3.0에서는 메트릭 전체 화면 및 exitFullscreen을 사용하여 확장 및 축소 기능을 유지하면서 동영상 플레이어 동작이 아닌 광고 소재 동작을 추적 할 수 있습니다. 2008 가이드 라인을 준수하면서 전체 화면 및 exitFullscreen을 사용하려면 전체 화면 및 확장에 공통 추적 URI를 사용하고 exitFullscreen 및 collapse에 다른 일반 URI를 사용하십시오.

**Video Player Implementation Note**
> 광고 소재에 하나 이상의 '<Tracking>'요소가있는 경우 동영상 플레이어는 해당 추적 이벤트가 재생 될 때 해당 추적 이벤트에 대해 관련 '<Tracking>'요소에서 식별 된 URI에서 추적 리소스를 요청해야합니다. 광고.

> '<ClickTracking>'요소가있는 경우 사용자가 광고 소재를 클릭하면 동영상 플레이어가 제공된 URI에서 추적 리소스를 요청해야합니다. 사용자가 광고 소재를 클릭 할 때 여러 개의 '<ClickTracking>'URI를 동시에 (또는 최대한 가깝게) 요청해야합니다.