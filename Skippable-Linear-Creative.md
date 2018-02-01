건너 뛸 수있는 선형 소재는 일반적으로 지정된 시간 (초)이 경과 한 후 건너 뛸 수있는 광고 소재입니다. 건너 뛸 수있는 광고 소재는 사용자 환경을 개선하고 게시자의 이탈률을 낮추며 게시자와 광고주는 완료된 광고 소재를 기반으로 결제를 협상 할 수있는 비즈니스 모델을 지원합니다. 건너 뛸 수있는 광고 소재를 지원하기 위해 VAST 3.0은 다음과 같은 기능을 제공합니다.

* skipoffset attribute for the `<Linear>` element
* skip event
* progress event

## Skipoffset Attribute
선형 광고 소재를 건너 뛸 수 있도록 지정하려면 광고 서버가 skipoffset 속성을 '<Linear>'요소에 포함해야합니다. skipoffset의 값은 HH : MM : SS 또는 HH : MM : SS.mmm 형식의 백분율 또는 n % 형식의 백분율입니다. 시간 오프셋의 .mmm 값은 밀리 초를 나타내며 선택 사항입니다. 이 skipoffset 값은 광고 소재 재생이 시작된 후에 건너 뛰기 컨트롤을 제공해야하는시기를 나타냅니다.

Time skipoffset: The following example provides a skipoffset of :05 seconds.
```xml
<Creative>
  <Linear skipoffset=”00:00:05”>...</Linear>
</Creative>
```
Percentage skipoffset: The following example provides a skipoffset of 10%.
```xml
<Creative>
  <Linear skipoffset=”10%”>...</Linear>
</Creative>
```
비디오 콘텐츠 게시자와 광고주는 허용되는 skipoffset 값을 협상해야합니다. 동영상 플레이어는 광고 소재가 허용되지 않는 skipoffset 값을 포함 할 때 제공된 URI에서 오류 추적 리소스를 요청해야합니다.

사용자가 건너 뛸 수있는 광고를 지원하는 동영상 플레이어는 허용되는 skipoffset 값으로 표시된 시간에 인터페이스에서 '건너 뛰기'컨트롤을 제공해야합니다. skipoffset 값이 제공되지 않으면 광고 소재가 표준 선형 광고 소재로 간주되어 그 것처럼 처리 될 수 있습니다.

건너 뛰기 컨트롤에 대한 UI 디자인은 게시자의 재량에 달려 있으며 광고주와 협상 할 수 있습니다.

## Skip Event
스킵 이벤트는 건너 뛴 선형 소재를 지원하기 위해 제공되며 선형 소재에서만 사용할 수 있습니다. 사용자가 건너 뛸 수있는 광고 소재를 건너 뛸 때 동영상 플레이어는 제공된 건너 뜀 이벤트 URI에서 추적 리소스를 요청해야합니다.

The following example provides a tracking URI for the skip event in a VAST 3.0 response:
```xml
<TrackingEvents>
  <Tracking event="skip">
    <![CDATA[ http://ad.server.com/skip/dot.gif ]]>
  </Tracking>
</TrackingEvents>
```
스킵 이벤트를 close 이벤트와 혼동해서는 안됩니다. 사용자가 플레이어 또는 창을 닫는 작업을 수행하는 경우에만 닫기 이벤트가 트리거되어야합니다. 한편 스킵 이벤트는 특정 스킵 컨트롤이 활성화 될 때 트리거됩니다.

## Progress Event
광고 건너 뛰기 여부와 관계없이 광고주 및 게시자는 건너 뛸 수있는 선형 광고 소재가 조회로 간주 될 때 협상 할 수있는 유연성이 필요합니다. 예를 들어 건너 뛸 수있는 광고를 지원하는 일부 공급 업체는 광고 소재가 재생 된 후 30 초가 지나면 조회수를 집계 할 수 있습니다. progress 이벤트에는 시간 값 (HH : MM : SS 또는 HH : MM : SS.mmm) 또는보기를 기록하는 타이밍을 나타내는 백분율 (n %) 값을 제공하는 오프셋 속성이 포함됩니다. creativeView 이벤트는이 경우보기를 추적하는 데 사용될 수 있지만 게시자와 광고주간에 세부 사항을 협상해야합니다.

다음 예는 선형 광고 소재가 최소 30 초 동안 재생 된 후에 트리거되는 진행 이벤트의 추적 URI를 제공합니다.
```xml
<TrackingEvents>
  <Tracking event="progress" offset=”00:00:30.000”>
    <![CDATA[ http://ad.server.com/view.gif ]]>
  </Tracking>
</TrackingEvents>
```
건너 뛸 수있는 선형 광고를 지원하는 동영상 플레이어는 진행 이벤트에 제공된 URI에 요청을 보내야합니다 (제공된 경우). 재생 시간을 알 수없는 경우 진행 오프셋을 백분율 값으로 제공하면 동영상 플레이어가 진행 이벤트를 무시할 수 있습니다. 오프셋 값이 다른 여러 진행 이벤트를 사용하여 선형 소재 타임 라인에서 다른 시간 지점을 추적 할 수 있습니다.

진행 상황 기록에 관계없이 게시자와 광고주는 진행 이벤트를 기반으로 조회수를 계산하는 조건을 협상해야합니다.

**General Implementation Note**
> 건너 뛸 수있는 광고 형식을 준수하는 동영상 플레이어는 진행 이벤트를 지원해야하지만 진행률 값을 기준으로 한 실제 카운트는 게시자와 광고주간에 협상 된 조건에 따라 달라집니다.

진행률 이벤트는 진행 오프셋을 25 %, 50 %, 75 % 및 100 %로 설정하면 사 분위 추적 이벤트 (즉, 1 분위, 중간, 3 분기, 완료)와 유사한 측정 항목을 제공합니다. 그러나 진행 이벤트는 별도로 추적되므로 쿼타 이벤트는 제공 될 때 계속 지원되어야합니다.