<StaticResource> 유형 (즉 이미지) 인 NonLinear 및 Companion 광고 소재는 광고를 클릭 할 때 광고주의 웹 페이지로 연결되는 클릭 연결 URI를 제공하는 방법이 필요합니다. <NonLinearClickThrough> 및 <CompanionClickThrough>에 대한 VAST 요소를 사용하면 광고주가 정적 이미지 광고 소재에 대한 클릭 연결 URI를 포함 할 수 있습니다. 대부분의 경우이 클릭 연결은 광고가 클릭되었다는 것을 적절한 사람에게 알리는 추적 정보도 제공합니다.

그러나 동영상 플레이어와 광고 단위 간의 커뮤니케이션에 VPAID와 같은 API를 사용하면 광고 단위가 클릭 연결을 처리 할 수 있습니다. 이 경우 비선형 광고 소재의 '<NonLinearClickTracking>'요소와 컴패니언 광고 소재의 '<CompanionClickTracking>'요소를 사용하여 추적 할 수 있습니다.

또한 인라인 소재 만 클릭 연결을 제공하므로 클릭 추적 요소를 사용하여 래퍼 응답에서 인라인 소재의 클릭 연결을 추적 할 수 있습니다.
아래 표는 VAST InLine 및 Wrapper 응답에서 정적 리소스 크리에이티브에 사용할 요소를 설명합니다.

| StaticResource Creative Type | InLine Creative | Wrapper Creative |
|:-------------|:-------------|:-----|
| NonLinear |
| Image | `<NonLinearClickThrough>` | `<NonLinearClickTracking>` |
| Flash with no apiFramework | `<NonLinearClickThrough>` | `<NonLinearClickTracking>` |
| Flash with apiFramework = clickTAG | `<NonLinearClickThrough>` | `<NonLinearClickTracking>` |
| Any static response <br>where the video palyer handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<NonLinearClickThrough>` | `N/A` |
| Any static response <br>where the ad unit handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<NonLinearClickThrough>` | `<NonLinearClickThrough>` |
| Companion* |
| Image | `<CompanionClickThrough>` | `<CompanionClickTracking>` |
| Flash with no apiFramework | `<CompanionClickTracking>` | `<CompanionClickTracking>` |
| Flash with apiFramework = clickTAG | `<CompanionClickTracking>` | `<CompanionClickTracking>` |
| Any static response <br>where the video palyer handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<CompanionClickThrough>` | `N/A` |
| Any static response <br>where the ad unit handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<CompanionClickThrough>` | `<CompanionClickThrough>` |

> When tracking clicks for Companion creative in a Wrapper that also include the creative resource files, then Companion creative should be treated as InLine creative and the <CompanionClickThrough> element should be used.