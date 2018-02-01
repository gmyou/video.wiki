## Macros
때로 광고 서버는 이벤트 URI를 추적 할 때 동영상 플레이어에서 메타 데이터를 수집하려고합니다. 예를 들어 추적 이벤트 URI에 액세스 할 때 동영상 플레이어 재생 헤드의 위치는 광고 서버에 유용하며 규정 된 추적 이벤트 당시에 만 알 수있는 데이터입니다. VAST 응답을 작성하고 제공 할 때이 데이터를 URI에 내장 할 수 없습니다.

다음 매크로를 사용하면 추적 URL에 액세스 할 때 동영상 플레이어가 광고 서버에 특정 세부 정보를 제공 할 수 있습니다.

* **[ERRORCODE]**: 관련 오류가 발생할 경우 2.4.2.3 절에 나열된 오류 코드 중 하나로 대체됩니다. URI를 추적하는 오류 용으로 예약되어 있습니다.
* **[CONTENTPLAYHEAD]**: 비디오 내용의 현재 시간 오프셋 "HH : MM : SS.mmm"으로 대체되었습니다.
* **[CACHEBUSTING]**: 임의의 8 자리 숫자로 대체 됨.
* **[ASSETURI]**: replaced with the URI of the ad asset being played.

When replacing macros, the video player must correctly percent-encode any characters as defined by
RFC 3986.

VAST는 URI 형식에 대한 지침을 제공하지는 않지만`[CACHEBUSTING]`매크로를 사용하면 트래 피킹이 간단 해져 광고 서버가 캐시 무효화를위한 적절한 매크로를 쉽게 검색하고 바꿀 수 있습니다.