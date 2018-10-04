### Wrapper Chain and Multiple Ad Management Using Attributes
VAST 응답 체인에서 추가 래퍼에 대한 관문 인 Wrapper는 후속 래퍼가 제공되지 못하도록하거나 후속 래퍼에서 광고를 어떻게 할 것인지 비디오 플레이어에 지시 할 수 있습니다.

예를 들어 래퍼 (Wrapper)는 비디오 플레이어를 광고용 네트워크로 리디렉션 할 수 있습니다. 대상 네트워크에 제공 할 광고가없는 경우 광고용 네트워크로 리디렉션 될 수 있습니다. 그러나 원래 래퍼는 광고 선택을 대상 네트워크로만 제한하려고 할 수 있습니다.

또 다른 예에서 래퍼는 광고 모음에 광고를 표시 할 수 있으며 하나의 광고 만 광고 모음에서 해당 위치를 채울 수 있도록 할 수 있습니다. 또는 광고 응답이없는 경우 래퍼는 빈 광고 게재 위치를 채우기 위해 추가 광고를 선택하는 방법에 대한 지침을 제공 할 수 있습니다.

Wrapper chain and multiple Ad management is handled with three attributes for the `<Wrapper>` element in VAST:

* **followAdditonalWrappers**: 요청 된 VAST 응답 이후의 후속 래퍼가 허용되는지 여부를 식별하는 부울 값입니다. false 인 경우 수신 된 래퍼 (인라인 VAST 응답이 아님)는 무시해야합니다. 그렇지 않으면 수신 된 VAST 래퍼를 수락해야합니다.
* **allowMultipleAds**: 요청 된 VAST 응답에 여러 광고가 허용되는지 여부를 나타내는 부울 값. true 인 경우 광고 모음과 독립 실행 형 광고가 모두 허용됩니다. false 인 경우 요청 된 VAST 응답의 첫 번째 독립 실행 형 Ad (즉 광고의 시퀀스 값 없음) 만 허용됩니다.
* **fallbackOnNoAd**: 요청 된 VAST 응답에서 광고가 반환되지 않을 때 사용 가능한 광고를 사용하기위한 지침을 제공하는 부울 값입니다. true 인 경우 동영상 플레이어는 사용 가능한 독립 실행 형 광고 중에서 하나를 선택해야합니다. false이고 래퍼가 광고 모음의 광고를 나타내면 동영상 플레이어는 광고 모음의 다음 광고로 이동해야합니다. 그렇지 않은 경우 동영상 플레이어는 광고없는 응답이 관련된 자체 재량에 따라이를 수행 할 수 있습니다.

**Infinite Loops**
광고를 게재 할 때 Wrappers 체인이 포함 된 경우 Wrappers 체인이 최종 InLine VAST 응답을 가져 오지 않는 무한 루프가 가능합니다. 비디오 플레이어는 이러한 루프를 감지하고 이에 따라 반응하도록 프로그래밍 할 수 있습니다.

### 4.0
#### 2.3.5.1 Infinite Loops and Dead Ends
When serving an ad involves a chain of wrappers, an infinite loop is possible where a chain of
16 VAST 4.0 © IAB AUSTRALIA, 2016
Video Player Implementation Note
The video player is responsible for requesting tracking pixels at appropriate times during the execution of a VAST ad response.

General Implementation Note
The video player must send requests to the URIs provided in tracking elements; however, the video player is not required to do anything with the response that is returned. The response is only to acknowledge an event and to comply with the HTTP protocol. This response is typically a 200 with a 1x1 pixel image in the response body (although the response could be of any other type).

Video Player Implementation Note
If multiple <Impression> elements are provided, they must be requested at the same moment in time or as close in time as possible. In particular for
a VAST response containing a <Linear> element, compliancy with the IAB Digital Video Measurement Guidelines. If any of the requests are delayed significantly, discrepancies may result in the counts of participating ad serving system.

Wrappers never results in a final inline VAST response. Another case involves a finite number of wrappers in which the resulting inline response is used as a decisioning mechanism to find an ad instead of delivering the ad as required. In these cases, the decisioning mechanism may never return an ad or may take too long to return the ad.

In general, wrappers should be limited to five before resulting in an inline response. If the player detects more than five wrappers, the player may reject any subsequent responses in the chain, replace the [ERRORCODE] macro in the VAST/Ad/Wrapper/Error URI if provided to indicate that the wrapper limit was reached, and move on to the next option for an ad. Error codes should be sent for all wrappers in the chain where provided.

VPAID 4.0 offers timeout settings to prevent an ad from taking too long to load. When an inline response fails to produce an ad within the timeframe identified in VPAID or other ad framework, the player may reject the ad, send error code 304 to indicate that no ad was produced in the given timeframe, and move on to the next option for an ad. Error codes should also be sent to any wrappers preceding the inline response.

**Video Player Implementation Note**
> 비디오 플레이어는 무한 래퍼 루프를 알고 있어야하며 `<Error>` 또는 다른 적절한 조치로 응답 할 준비가되어 있어야합니다.

### Wrapper Creative
래퍼는 비디오 플레이어를 광고의 다른 서버로 리디렉션하므로 래퍼의 광고 소재는 선택 사항입니다. 경우에 따라 광고의 컴패니언 광고 소재가 래퍼의 리소스 파일에 포함될 수 있으며 동영상 플레이어를 광고의 인라인 선형 또는 비선형 부분에 대한 다른 서버로 리디렉션하는 경우도 있습니다.

Wrapper의 크리에이티브 요소는 일반적으로 Wrapper 이후에 제공되는 InLine 소재의 추적 정보를 수집하는 데 사용됩니다. Wrapper에 `<Creatives>`요소가 포함되어 있다면 하나 이상의 `<Creative>`요소가 포함될 수 있지만 필수는 아니며 빈 `<Creatives>` 요소도 허용됩니다. 각각의 `<Creative>` 요소는`<Linear>`,`<NonLinearAds>`,`<CompanionAds>`중 하나를 포함 할 수 있습니다.
Wrapper creative differ from InLine creative. The following sections describe each in detail.

### Linear Creative Format within a Wrapper
래퍼 선형 소재와 인라인 소재의 가장 중요한 차이점은 래퍼 선형 소재에 미디어 파일이 없음을들 수 있습니다. 래퍼 선형 소재에서 허용되는 요소는 `<VideoClick>` 및 `<TrackingEvents>`뿐입니다. 이러한 추적 요소를 사용하면 래퍼 다음에 게재되는 인라인 선형 소재에서 발생하는 모든 이벤트에 대해 래퍼에서 추적 데이터를 수집 할 수 있습니다.

A Linear creative in a VAST Wrapper is structured as illustrated in the following diagram:

![Linear Creative Format within a Wrapper](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.4.png?raw=true)

**Video Player Implementation Note**
동영상 플레이어는 게재되는 InLine 선형 광고에서 관련 추적 이벤트가 발생할 때마다 `<TrackingEvents>`및 `<VideoClick>`의 래퍼 요소에 제공된 각 추적 URI에 요청을 보내야합니다.

Please see section 2.3.1.7 for details about tracking Linear creative.

### NonLinear Creative Format within a Wrapper
The Wrapper `<Creative>` element may contain up to one `<NonLinearAds>` element. One or more optional `<NonLinear>` and `<TrackingEvents>` elements may be included.

**Important Implementation Note**
> 비선형 리소스 요소는 VAST 3.0의 래퍼 형식에서 제거됩니다. NonLinear 리소스 파일은 Wrapper 응답으로 제공되는 경우가 거의 없지만이 변경 사항은 중요하므로주의해야합니다.

각각의`<NonLinear>`Wrapper 엘리먼트는 추적 목적으로 구조화 될 수 있으며, 래퍼 (Wrapper) 이후에 제공되는 인라인 비선형 응답을 추적하는데 사용됩니다. Wrapper의 `<NonLinearAds>`엘리먼트는 다음 그림과 같이 구성 될 수있다.

![NonLinear Creative Format within a Wrapper](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.5.png?raw=true)

래퍼에서 지정된 웹 페이지를 여는 것은 인라인 응답에서만 수행 될 수 있기 때문에 <NonLinearClickthrough> 요소는 포함되지 않습니다. Wrapper의 `<NonLinearClickTracking>`요소는 인라인 비선형 광고 소재의 클릭 연결 액티비티를 추적하는 데 사용됩니다. See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

인라인 광고 소재의 관련 추적 이벤트는 래퍼 응답에 포함될 수 있으며 특정 이벤트가 발생할 때 래퍼 광고 서버에 알리는 데 사용됩니다. See section 2.3.4.5 for details on tracking NonLinear creative.

**Video Player Implementation Note**
> All `<NonLinearAds>` tracking elements in a Wrapper response must be respected. Please review section 2.3.4.5 regarding NonLinear tracking details.

### Companion Creative Format in Wrapper Ads
선형 및 비선형 광고 소재와 달리 컴패니언 광고 소재는 VAST 래퍼 응답 내에서 직접 게재 될 수 있지만 추적 용도로 사용될 수도 있습니다. 컴패니언 광고 소재가 래퍼 응답에 포함되지 않은 경우 컴패니언 추적 이벤트 (선택 사항) 만 제공해야합니다.

The structure for a Companion in a Wrapper response that is used for tracking purposes is illustrated in the following diagram.

![Companion Creative Format in Wrapper Ads](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.6.png?raw=true)

`<CompanionClickTracking>'요소를 사용하여 래퍼에서 인라인 컴패니언 클릭 연결을 추적 할 수 있습니다. See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

**Ad Server Implementation Note**
> `<CompanionClickTracking>`요소는 래퍼에서 사용되어 InLine Companion 광고 소재의 클릭 수를 추적 할 수 있습니다. 그러나 여러 래더 광고가 제공 될 때 적절한 Wrapper 추적 요소에 대한 인라인 클릭 연결의 정확한 연결은 정확하지 않을 수 있습니다.

인라인 응답에 여러 컴패니언 광고 소재가 포함되어있는 경우 컴패니언 클릭 스루 이벤트를 래퍼 추적 요소와 연결해야하는지 식별하는 것은 어려울 수 있습니다. 동영상 플레이어는 자체 재량에 따라 인라인 컴패니언 클릭 연결 액티비티를 래퍼 `<CompanionClickTracking>`이벤트에 연결할 수 있습니다. 컴패니언 id 속성은 제공된 경우 유용한 연결이거나 동영상 플레이어가 `width` 및 `height` 속성과 일치 할 수 있습니다.

**Video Player Implementation Note**
> 동영상 플레이어는 인라인 컴패니언 클릭 연결 액티비티와 래퍼의 적절한 `<CompanionClickTracking>`요소를 연결해야합니다. 연결 방법은 동영상 플레이어의 재량에 달려 있습니다.

래퍼 내에서 컴패니언 광고 소재를 직접 게재하는 VAST 래퍼 응답 구조는 인라인 VAST 응답 구조와 동일하며 2.3.3.1 절에 설명되어 있습니다.

동영상 플레이어가 `<Wrapper>`요소 내에 직접 제공된 광고 소재의 컴패니언 광고를 표시하면 동영상 플레이어는 `<InLine>`요소에서 제공 한 광고를 추적하는 것과 같은 방식으로 컴패니언 광고를 추적해야합니다.

### Wrapper Conflict Management and Precedence
컴패니언 광고 소재가 래퍼 응답에 직접 포함되면 충돌이 발생할 수 있습니다. VAST 광고에서 여러 래퍼 또는 하나의 인라인 응답이 제공되는지 여부에 상관없이 모든 광고 소재는 동일한 소재 개념의 일부로 제공되며 동영상 플레이어는 응답에 표시된 모든 광고 소재를 표시해야합니다 (또는 응답). 그러나 충돌이 발생하면 동영상 플레이어는 인라인 응답과 가장 가까운 광고 소재를 선호해야합니다.

예를 들어 래퍼에 컴패니언 광고 소재가 포함되어 있고 인라인 응답에 컴패니언 광고 소재가 포함되어있는 경우 두 광고 소재가 충돌없이 표시 될 수없는 경우 인라인 응답의 컴패니언 광고 소재를 선택해야합니다.

다른 예에서 인라인 응답에 컴패니언 광고 소재가 없지만 둘 이상의 래퍼에 컴패니언 광고 소재가 포함 된 경우 인라인 응답과 가장 근접한 래퍼 광고가 우선되어야합니다. 그러나 여러 광고 소재가 충돌없이 게재 될 수있는 경우 동영상 플레이어는 가능한 모든 광고 소재를 표시하려고 시도해야합니다.