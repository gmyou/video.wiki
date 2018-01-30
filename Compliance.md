# VAST Implementation Details
이 섹션에서는 VAST 가이드 라인을 준수하는 것으로 간주하려는 광고 서버 및 동영상 플레이어에 대한 세부 요구 사항을 제공하므로 두 VAST 호환 시스템이 예상대로 작동하여 상호 운영이 가능하도록 보장합니다. 일반적인 VAST 개념과 다양한 광고 형식에 대한 요구 사항이 모두 제공됩니다.

## Compliance
VAST는 광고 응답의 형식과 동영상 플레이어가 응답을 처리하는 방법을 지정합니다. VAST가 효과적이기 위해서는 광고 서버와 동영상 플레이어가이 문서에 설명 된 가이드 라인을 채택해야합니다.
일반적으로 동영상 플레이어는 요청하는 광고 만 수락해야하며 광고 서버 응답은 의도 된 광고 형식으로 표시되어야합니다. 예를 들어 동영상 플레이어가 비선형 광고를 요청했지만 선형 광고를 수신하면 동영상 플레이어는 선형 광고를 표시 할 것으로 예상되지 않습니다. 마찬가지로 표준 선형 광고가 요청되었지만 건너 뛸 수있는 선형 광고가 수신되는 경우 동영상 플레이어는 건너 뛸 수있는 선형 광고를 표시 할 필요가 없으며 동영상 플레이어가 건너 뛸 수있는 광고를 선형 광고로 재생해야합니까 (건너 뛰기 컨트롤 없음).
일반적인 지원에 대한 세부 정보는이 문서 전체에서 VAST 광고 형식별로 섹션에 포함되어 있습니다.

### Ad Server
VAST 규격 광고 서버는이 문서에 정의 된 VAST XML 스키마를 준수하는 광고 응답을 제공 할 수 있어야합니다. 또한 광고 서버는 동영상 플레이어가 VAST 광고 응답을 실행 한 결과로 발생한 후속 추적 및 오류 요청을 수신 할 수 있어야합니다.

### Video Player
VAST 호환 동영상 플레이어는 VAST 광고 응답에서 제공하는 지침에 따라 동영상 플레이어의 명시된 형식 지원에 따라 VAST 응답으로 광고를 표시 할 수 있어야합니다.

* Rendering the ad asset(s) correctly
* Respecting ad server instructions in a VAST response including those of any subsequent ad servers
called in a chain of VAST wrapper responses, providing the responses are VAST-compliant
* Responding to supported user-interactions
* Sending appropriate tracking information back to the ad server
* Supporting XML conventions such as standard comment syntax (i.e. acknowledge VAST comments in
the standard XML syntax: `<!--comment-->`)

적절한 광고 디스플레이 및 VAST 지원에 대한 세부 정보는이 문서 전체에서 정의됩니다.

**Requesting VAST Ad Format**
VAST 3.0에서는 여러 형식이 VAST 준수 옵션으로 제공됩니다. (자세한 내용은 섹션 2.3 참조) 게시자는 규정 준수를 위해 지원하는 형식을 선언해야하지만 동영상 플레이어는 광고를 요청할 때 지원하는 형식도 전달할 수 있어야합니다. 이를 수행하는 메커니즘은 VAST의 범위를 벗어나지 만 고려해야합니다.

**Imposing VAST Structure**
게시자는 동영상 플레이어에서 수락하고 표시 할 요구 사항 (파일 크기, 동영상 유형, 컴패니언 사양 등)을 설정하는 것이 좋습니다. 광고주는 동영상 광고 캠페인을 개발할 때 항상 게시자 요구 사항을 논의해야합니다.
그러나 게시자가 VAST 광고 응답에 요구 사항을 충족하는 항목에 대한 세부 정보 만 포함하도록 요구하면 VAST에서 제공하는 교차 플랫폼 동영상 광고 게재의 정신이 상실됩니다.
예를 들어 VAST는 광고 서버에 여러 미디어 파일 (다양한 동영상 플레이어의 요구 사항을 충족하는 각 동영상 유형별로 하나씩)을 포함하는 수단을 제공합니다. 각 동영상 플레이어는 게시자 요구 사항을 충족하는 미디어 파일에 대한 VAST 응답을 구문 분석 할 수 있습니다. 이러한 VAST 응답은 수정하지 않고 여러 동영상 플레이어에 게재 될 수 있습니다.
그러나 게시자가 VAST 광고 태그에 요구 사항과 관련된 요소 만 포함하도록 규정하면 (즉 요구 사항을 충족하는 미디어 파일 하나) VAST 응답은 해당 게시자에게만 제공 될 수 있습니다 정확히 똑같은 요구 사항을 가지고 일어난다).
광범위한 요구 사항을 충족하는 세부 정보로 동적 VAST 응답을 만드는 광고 서버의 기능을 제한하면 VAST에서 제공하도록 설계된 이점이 크게 제한됩니다. VAST 가이드 라인은 게시자가 특정 VAST 구조를 부과하는 것을 제한하지 않지만이 방법은 권장되지 않습니다. 대신 게시자는 요구 사항을 충족하고 지원되지 않는 세부 정보는 무시하는 광고 정보가 포함 된 VAST 응답을 수락하는 것을 고려해야합니다.

### VAST Format Compliance
VAST는 몇 가지 별개의 동영상 광고 형식을 다루지 만 광고 게재 및 동영상 게시자 조직은 모든 형식을 지원하지 않을 수 있습니다. 예를 들어 일부 공급 업체는 컴패니언을 사용하여 선형 광고 만 게재하도록 선택할 수 있습니다. 마찬가지로 일부 게시자는 동영상 플레이어에서 비선형 광고 만 지원할 수 있습니다.
VAST 3.0에서는 5 개의 동영상 광고 형식이 지정되어 동영상 광고 조직이 선택한 광고 형식의 하위 집합 만 지원하면서 VAST를 준수 할 수 있습니다.
VAST 준수 형식은 다음과 같습니다.

1. Linear Ads
2. NonLinear Ads
3. Companion Ads
4. Skippable Linear Ads
5. Ad Pods

VAST 규정 준수를 위해 IAB의 인감을 표시하려는 회사는 해당 기술이 지원하는 다섯 가지 광고 형식 중 어떤 것을 선언해야합니다.

**Note**
> 두 사양 모두 서로 및 VAST에 독립적이므로 IAB VPAID 및 VMAP 사양은 형식 준수 목록에서 제외됩니다. 하나의 스펙을 준수한다고해서 다른 스펙을 준수하는 것은 아닙니다. 두 사양 모두에 대한 준수 여부를 별도로 선언해야합니다.

### Minimal Compliance
또한 회사가 준수해야한다고 선언 한 VAST 형식에 관계없이 모든 광고 서버 및 동영상 플레이어는 다음을 포함하여 모든 카테고리에 적용되는 광범위한 일반 VAST 기능을 준수해야합니다.

1. Inline and Wrapper Ads (to support multiple ad-serving vendors)
2. Tracking Events
3. Error Reporting
4. Industry Icons (such as for in-ads notice supporting OBA self-regulation)

VAST 호환 기술로 작업 할 때 회사는 위의 모든 일반 기능이 지원 될 것으로 기대할 수 있어야합니다.

### Browser Security for FlashTM and JavaScriptTM
최신 브라우저는 Adobe Flash 및 JavaScript 런타임 환경이 다른 서버의 데이터를 검색하지 못하도록 제한합니다. 일반적인 VAST 응답은 다른 서버에서 가져온 것이기 때문에 각각에 대해 조치를 취해야합니다.

**crossdomain.xml for Flash**

플래시 동영상 플레이어에서 VAST 응답을 허용하려면 광고 서버가 루트 HTTP 도메인에 crossdomain.xml 파일을 제공해야합니다. 예를 들어 adserver.com은 다음과 같이 파일을 제공해야합니다.

http://adserver.com/crossdomain.xml

Flash 비디오 플레이어는 데이터를 보내는 서버의 루트 도메인을 확인합니다. xml은 다음을 포함하는 단순한 파일입니다.

```xml
<cross-domain-policy> <allow-access-from domain=”*”>
<cross-domain-policy>
```

domain 속성의 별표 (*) 값을 사용하면 모든 Flash 비디오 플레이어가 crossdomain.xml 파일을 제공하는 서버의 데이터를 수락 할 수 있습니다.

For more information, visit http://kb2.adobe.com/cps/142/tn_14213.html

**Cross Origin Resource Sharing (CORS) for JavaScript**
자바 스크립트 동영상 플레이어가 VAST 응답을 받도록하려면 광고 서버가 VAST 응답을 포함하는 http 파일에 CORS 헤더를 포함해야합니다. CORS 헤더의 형식은 다음과 같아야합니다.

Access-Control-Allow-Origin: <origin header value> 
Access-Control-Allow-Credentials: true

이 HTTP 헤더를 사용하면 모든 출처의 광고 플레이어가 광고 서버 출신의 VAST 응답을 읽을 수 있습니다. Access-Control-Allow-Origin의 값은 광고 요청과 함께 전송 된 Origin 헤더의 값이어야합니다.

Access-Control-Allow-Credentials 헤더를 true로 설정하면 쿠키를 제대로 보내고받을 수 있습니다.

For more information, visit http://www.w3.org/TR/cors

### XML Namespace
VAST가 VMAP 또는 VAST 확장 프로그램과 같이 다른 XML 템플릿과 함께 사용될 때마다 하나의 요소가 다른 요소와 혼동되지 않도록 각각에 대해 네임 스페이스를 선언해야합니다.

For more information, visit: http://www.w3.org/TR/REC-xml-names/
