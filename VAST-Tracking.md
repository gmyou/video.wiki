VAST 형식으로 게재 된 광고를 추적하는 작업은 VAST 응답의 여러 수준에서 VAST 추적 요소 모음을 사용하여 수행됩니다. 이러한 추적 요소에는 VAST 응답을 보낸 광고 서버의 리소스 파일 또는 위치에 대한 URI가 각각 포함됩니다. 리소스 파일은 대개 1x1 투명 픽셀 이미지 (즉, 추적 픽셀)이며 호출 될 때 해당 추적 픽셀에 특정한 이벤트를 기록합니다.

**Video Player Note**
> 동영상 플레이어는 VAST 광고 응답을 실행하는 동안 적절한 시간에 추적 픽셀을 요청해야합니다.

대부분의 추적 요소는 광고 서버에 포함시키기위한 선택 사항이지만, 포함되어있는 경우 동영상 플레이어는 적절한 시간에 제공된 URI에서 리소스 파일을 요청해야합니다. 광고주와 게시자는 청구서 발송, 캠페인 효율성, 시장 분석 및 기타 중요한 비즈니스 인텔리전스 및 회계에 대한 정확한 추적 기록에 의존합니다. 업계 전반에 걸친 좋은 추적 관행은 디지털 비디오 광고의 성공과 성장에 중요합니다.

**Note**
> 동영상 플레이어는 추적 요소에 제공된 URI로 요청을 보내야합니다. 그러나 동영상 플레이어는 반환 된 응답을 처리 할 필요가 없습니다. 응답은 이벤트를 확인하고 HTTP 프로토콜을 준수하기위한 것입니다. 이 응답은 일반적으로 응답 본문에 1x1 픽셀 이미지가 포함 된 200입니다 (응답은 다른 유형이 될 수 있음).

## Summary of VAST Tracking Elements
다음 VAST 추적 요소 목록에는 VAST의 각 수준에서 제공되는 추적 옵션이 요약되어 있습니다.

* `<VAST>` Tracking Elements
    * `<Error>` 동영상 플레이어가 '광고 없음'응답을 받으면 요청해야하는 추적 리소스에 대한 URI를 포함합니다.
* `<InLine>` and `<Wrapper>` Tracking Elements
    * `<Error>` 어떤 이유로 인라인 광고를 게재 할 수없는 경우 동영상 플레이어가 요청해야하는 추적 리소스에 대한 URI를 포함합니다.
    * `<Impression>` 광고가 추적 될 때 동영상 플레이어가 요청해야하는 추적 리소스에 대한 URI를 포함합니다. 
    * 일반적으로 인라인 광고의 첫 번째 프레임이 사용자에게 표시 될 때 '노출'측정 항목을 계산해야합니다.
* `<Linear>` Tracking Elements
    *  `<TrackingEvents>` a container for the elements of the following type:
        * `<Tracking>`은 추적 자원에 대한 URI를 포함한다.
특정 명명 된 이벤트가 선형 소재 재생 중에 발생합니다 (이벤트 이름은이 요소의 속성으로 전달됩니다). 서버는 지정된 이벤트와 연관된 메트릭을 추적하기 위해이 URL에 대한 요청을 사용할 수 있습니다
    * `<VideoClicks>` a container for elements of the following types:
        * `<ClickThrough>`에는 동영상 플레이어가 요청하고 표시해야하는 페이지에 대한 URI가 포함됩니다
선형 광고가 재생되는 동안 사용자가 비디오 프레임을 클릭하면 웹 브라우저 창에 표시됩니다 ( '클릭 연결'또는 '방문 페이지'URI라고 함). 서버는이 URI에 대한 요청을 사용하여 '클릭률'측정 항목을 추적 할 수도 있습니다.
        * `<ClickTracking>`에는 선형 광고가 재생되는 동안 사용자가 동영상 프레임을 클릭 할 때 동영상 플레이어가 요청해야하는 위치 또는 파일에 대한 URI가 포함됩니다. 서버는이 URI에 대한 요청을 사용하여 '클릭률'측정 항목을 추적 할 수도 있습니다.
        * `<CustomClick>`에는 재생 중에 선형 버튼과 관련된 특정 버튼, 링크 또는 다른 클릭 유도 문안을 클릭 할 때 동영상 플레이어가 요청해야하는 위치 또는 파일에 대한 URI가 포함됩니다. 웹 브라우저 창에서 새 페이지; ClickThrough 및 CustomClick URL을 동시에 (즉, 동일한 클릭에 대해) 요청해서는 안됩니다.
    * `<IconClicks>` a container in the Icons/Icon element for elements of the following types:
        * `<IconClickThrough>`는 비디오 플레이어가 열어야하는 웹 페이지의 URI를 포함합니다
사용자가 표시되는 아이콘 광고를 클릭하면 웹 브라우저 창
광고와의 연관성; 클릭 추적에 사용할 수도 있습니다.
        * `<IconClickTracking>`은 비디오 플레이어가 취해야 할 위치 나 파일의 URI를 포함합니다
사용자가 아이콘 크리에이티브를 클릭하면 요청
    * `<IconViewTracking>`에는 비디오 플레이어가 요청할 위치 또는 파일에 대한 URI가 포함됩니다
아이콘 / 아이콘 크리에이티브가 사용자에게 표시됩니다.
<Companion> Tracking Elements (See Section 2.2.5.2 for more information)
    * `<CompanionClickThrough>`에는 사용자가 컴패니언 광고 소재를 클릭 할 때 웹 브라우저 창에서 동영상 플레이어가 열어야하는 웹 페이지의 URI가 포함됩니다. URI는 클릭 연결 추적에 사용될 수도 있습니다.
    * `<CompanionClickTracking>`에는 사용자가 컴패니언 광고 소재를 클릭 할 때 동영상 플레이어가 요청해야하는 위치 또는 파일에 대한 URI가 포함됩니다. 광고 소재가 클릭을 처리 할 때 InLine 소재의 클릭 연결을 추적하는 데 사용됩니다. 래퍼 광고에서 URI는 래퍼 이후에 발생하는 인라인 응답에 대한 클릭 연결을 추적하는 데 사용됩니다
* `< NonLinearAds>` Tracking Elements
    * `<TrackingEvents>` a container for elements of the following type:
        * <추적>에는 동영상 플레이어가 요청할 위치 또는 파일의 URI가 포함됩니다.
특정 명명 된 이벤트가 비선형 소재 재생 중에 발생합니다 (이벤트 이름은이 요소의 속성으로 전달됩니다). 서버는 이러한 이벤트와 연관된 메트릭을 추적하기 위해이 URL에 대한 요청을 사용할 수 있습니다
* `< NonLinear>` Tracking Elements (See Section 2.2.5.2 for more information)
    * `<NonLinearClickThrough>` contains a URI for a Webpage that the video player should open in
a Web browser window when the user clicks on the Nonlinear creative
    * `<NonLinearClickTracking>`에는 동영상 플레이어가 있어야하는 위치 또는 파일에 대한 URI가 포함됩니다.
사용자가 비선형 광고 소재를 클릭하면 요청; 광고 소재가 클릭을 처리 할 때 인라인 클릭을 추적하는 데 사용됩니다. 래퍼 광고에서 URI는 래퍼 이후에 발생하는 인라인 응답에 대한 클릭 연결을 추적하는 데 사용됩니다

모든 추적 요소는 InLine 응답이 반환되지 않을 때만 사용되기 때문에`<Error>`요소를 제외하고 InLine 및 Wrapper 형식에서 사용할 수 있습니다.