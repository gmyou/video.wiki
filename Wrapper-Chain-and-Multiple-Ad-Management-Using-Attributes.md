****### Wrapper Chain and Multiple Ad Management Using Attributes
VAST 응답 체인에서 추가 래퍼에 대한 관문 인 Wrapper는 후속 래퍼가 제공되지 못하도록하거나 후속 래퍼에서 광고를 어떻게 할 것인지 비디오 플레이어에 지시 할 수 있습니다.

예를 들어 래퍼 (Wrapper)는 비디오 플레이어를 광고용 네트워크로 리디렉션 할 수 있습니다. 대상 네트워크에 제공 할 광고가없는 경우 광고용 네트워크로 리디렉션 될 수 있습니다. 그러나 원래 래퍼는 광고 선택을 대상 네트워크로만 제한하려고 할 수 있습니다.

또 다른 예에서 래퍼는 광고 모음에 광고를 표시 할 수 있으며 하나의 광고 만 광고 모음에서 해당 위치를 채울 수 있도록 할 수 있습니다. 또는 광고 응답이없는 경우 래퍼는 빈 광고 게재 위치를 채우기 위해 추가 광고를 선택하는 방법에 대한 지침을 제공 할 수 있습니다.

Wrapper chain and multiple Ad management is handled with three attributes for the `<Wrapper>` element in VAST:

* **followAdditonalWrappers**: 요청 된 VAST 응답 이후의 후속 래퍼가 허용되는지 여부를 식별하는 부울 값입니다. false 인 경우 수신 된 래퍼 (인라인 VAST 응답이 아님)는 무시해야합니다. 그렇지 않으면 수신 된 VAST 래퍼를 수락해야합니다.
* **allowMultipleAds**: 요청 된 VAST 응답에 여러 광고가 허용되는지 여부를 나타내는 부울 값. true 인 경우 광고 모음과 독립 실행 형 광고가 모두 허용됩니다. false 인 경우 요청 된 VAST 응답의 첫 번째 독립 실행 형 Ad (즉 광고의 시퀀스 값 없음) 만 허용됩니다.
* **fallbackOnNoAd**: 요청 된 VAST 응답에서 광고가 반환되지 않을 때 사용 가능한 광고를 사용하기위한 지침을 제공하는 부울 값입니다. true 인 경우 동영상 플레이어는 사용 가능한 독립 실행 형 광고 중에서 하나를 선택해야합니다. false이고 래퍼가 광고 모음의 광고를 나타내면 동영상 플레이어는 광고 모음의 다음 광고로 이동해야합니다. 그렇지 않은 경우 동영상 플레이어는 광고없는 응답이 관련된 자체 재량에 따라이를 수행 할 수 있습니다.

**Infinite Loops**
광고를 게재 할 때 Wrappers 체인이 포함 된 경우 Wrappers 체인이 최종 InLine VAST 응답을 가져 오지 않는 무한 루프가 가능합니다. 비디오 플레이어는 이러한 루프를 감지하고 이에 따라 반응하도록 프로그래밍 할 수 있습니다.

**Video Player Implementation Note**
> 비디오 플레이어는 무한 래퍼 루프를 알고 있어야하며`<Error> '또는 다른 적절한 조치로 응답 할 준비가되어 있어야합니다.

### Wrapper Creative
래퍼는 비디오 플레이어를 광고의 다른 서버로 리디렉션하므로 래퍼의 광고 소재는 선택 사항입니다. 경우에 따라 광고의 컴패니언 광고 소재가 래퍼의 리소스 파일에 포함될 수 있으며 동영상 플레이어를 광고의 인라인 선형 또는 비선형 부분에 대한 다른 서버로 리디렉션하는 경우도 있습니다.

Wrapper의 크리에이티브 요소는 일반적으로 Wrapper 이후에 제공되는 InLine 소재의 추적 정보를 수집하는 데 사용됩니다. Wrapper에 `<Creatives>`요소가 포함되어 있다면 하나 이상의 `<Creative>`요소가 포함될 수 있지만 필수는 아니며 빈 `<Creatives>` 요소도 허용됩니다. 각각의 `<Creative>` 요소는`<Linear>`,`<NonLinearAds>`,`<CompanionAds>`중 하나를 포함 할 수 있습니다.
Wrapper creative differ from InLine creative. The following sections describe each in detail.

### Linear Creative Format within a Wrapper
래퍼 선형 소재와 인라인 소재의 가장 중요한 차이점은 래퍼 선형 소재에 미디어 파일이 없음을들 수 있습니다. 래퍼 선형 소재에서 허용되는 요소는 '<VideoClick> 및 <TrackingEvents>뿐입니다. 이러한 추적 요소를 사용하면 래퍼 다음에 게재되는 인라인 선형 소재에서 발생하는 모든 이벤트에 대해 래퍼에서 추적 데이터를 수집 할 수 있습니다.

A Linear creative in a VAST Wrapper is structured as illustrated in the following diagram:

![Linear Creative Format within a Wrapper](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.4.png?raw=true)

**Video Player Implementation Note**
동영상 플레이어는 게재되는 InLine 선형 광고에서 관련 추적 이벤트가 발생할 때마다 `<TrackingEvents>`및 `<VideoClick>`의 래퍼 요소에 제공된 각 추적 URI에 요청을 보내야합니다.

Please see section 2.3.1.7 for details about tracking Linear creative.

### NonLinear Creative Format within a Wrapper
The Wrapper `<Creative>` element may contain up to one `<NonLinearAds>` element. One or more optional `<NonLinear>` and `<TrackingEvents>` elements may be included.

**Important Implementation Note**
> NonLinear resource elements are removed from the Wrapper format in VAST 3.0. While NonLinear resource files may have rarely, if ever, been provided in a Wrapper response, this change is significant and should be noted.

Each `<NonLinear>` Wrapper element may be structured for tracking purposes, used for tracking the Inline NonLinear response served subsequent to the Wrapper. The `<NonLinearAds>` element for a Wrapper may be structured as illustrated in the following diagram.

![NonLinear Creative Format within a Wrapper](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.5.png?raw=true)

In the Wrapper, the `<NonLinearClickthrough>` element is not included because opening a specified Webpage can only be done in the Inline response. The `<NonLinearClickTracking>` element in the Wrapper is used to track clickthrough activity from the Inline NonLinear creative. See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

Other tracking events relevant to those in the Inline creative can also be included in the Wrapper response and are used to notify the Wrapper Ad server when specific events occurred. See section 2.3.4.5 for details on tracking NonLinear creative.

**Video Player Implementation Note**
> All `<NonLinearAds>` tracking elements in a Wrapper response must be respected. Please review section 2.3.4.5 regarding NonLinear tracking details.

### Companion Creative Format in Wrapper Ads
Unlike Linear and NonLinear creative, Companion creative can be served directly within a VAST Wrapper response but may also be used for tracking purposes. When Companion creative are not included in the Wrapper response, only Companion tracking events (which are optional) need to be provided.

The structure for a Companion in a Wrapper response that is used for tracking purposes is illustrated in the following diagram.

![Companion Creative Format in Wrapper Ads](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.6.png?raw=true)

An Inline Companion clickthrough can be tracked in the Wrapper using the `<CompanionClickTracking>` element. See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

**Ad Server Implementation Note**
> The `<CompanionClickTracking>` element can be used in a Wrapper to track clicks on InLine Companion creative. However, correct association of the Inline clickthrough to the appropriate Wrapper tracking element may not be an exact match when multiple Companions are offered.

When multiple Companion creative are included in the Inline response, identifying which Companion clickthrough event should be associated with the Wrapper tracking element can be difficult. The video player may associate Inline Companion clickthrough activity to Wrapper `<CompanionClickTracking>` events at its own discretion. The Companion id attribute may be a useful association if provided, or the video player can match width and height attributes.

**Video Player Implementation Note**
> The video player must attempt to associate Inline Companion clickthrough activity with appropriate `<CompanionClickTracking>` elements in the Wrapper if provided. Methods for association are at the video player’s discretion.

The structure for a VAST Wrapper response that serves Companion creative directly within the Wrapper is identical to the structure for an Inline VAST response and is illustrated in section 2.3.3.1.

When the video player displays a Companion Ad from creative that was provided directly within the `<Wrapper>` element, the video player should track the Companion Ad the same way it would track an Ad provided in an `<InLine>` element.

### Wrapper Conflict Management and Precedence
When Companion creative are included directly in the Wrapper response, conflict may occur. In a VAST Ad, whether served with multiple Wrappers or in one Inline response, all creative offered is intended to be part of the same creative concept, and the video player should attempt to display all creative presented in the response (or in a chain of responses). However, when conflict occurs, the video player should favor creative offered closest to the Inline response.

For example, if a Wrapper contains Companion creative and the Inline response also contains Companion creative, the Companion creative in the Inline response should be selected (unless both creative can be displayed without conflict).

In another example, if the Inline response is absent of any Companion creative but two or more Wrappers contain Companion creative, then creative for the Wrapper served closest to the Inline response should be favored. However, if multiple creative can be served without conflict, the video player should attempt to display whatever creative it can.