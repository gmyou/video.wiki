VAST 호환 광고 응답은 XML 1.0과 호환되는 올바른 형식의 XML 문서이므로 문자 엔티티 및 `<! - XML comments ->`와 같은 표준 XML 요구 사항을 준수해야합니다. 또한이 문서와 함께 배포되는 VAST 3.0 XML 스키마 정의 (XSD)에 대한 스키마 검사를 통과해야합니다. 마지막으로 VAST 3.0 XSD에서 표현할 수없는 특정 종속성을 준수해야합니다. 이러한 종속성은이 섹션에서 설명하고이 문서 전체에서 자세히 설명합니다.

# Declaring the VAST response
모든 VAST 응답은 동일한 일반 구조를 공유합니다. 각 VAST 응답은 응답이 준수하는 공식 버전을 나타내는 version 속성과 함께 최상위 요소로`<VAST> '로 선언됩니다. 예를 들어 VAST 3.0 응답은 다음과 같이 선언됩니다.
```xml
<VAST version=”3.0”>
```
모든 XML 문서와 마찬가지로, 각 요소는 요소 내에 중첩 된 세부 사항이 제공된 후에 닫혀 야합니다. 다음 예는 하나의 중첩 된 <Ad> 요소가있는 VAST 응답입니다.
```xml
<VAST version=”3.0”> <Ad>
<!--ad details go here--> </Ad>
</VAST>
```

# The Root `<Ad>` Element
'<VAST>'요소 내에는 하나 이상의 <Ad> 요소가 있습니다. 광고주와 동영상 콘텐츠 게시자는 '<Ad>'요소를 계약서에 정의 된 광고 항목 비디오 광고 (일반적으로 게재 신청서)와 연결할 수 있습니다. 광고 항목 광고는 일반적으로 표시 할 광고 소재, 가격, 게재 ​​일정, 타겟팅 등을 지정합니다.

VAST에서 '<Ad>'요소에는 동영상 플레이어가 광고 소재를 표시하고 추적하는 데 필요한 모든 정보가 포함되어 있으며 종종 당사자 간의 계약에서 동영상 광고의 광고 항목으로 매핑됩니다. VAST '<Ad>'요소와 계약의 광고 항목이 연결되는 것은 일반적이지만 항상 그런 것은 아닙니다. 계약서가 광고를 정의하는 방법에 관계없이 VAST는 다음 섹션에서 설명하는 것처럼 매우 구조적인 방식으로 광고를 정의합니다.

VAST 응답은 여러 광고를 제공 할 수 있습니다. 하나의 <Ad> 요소가 가장 많이 사용되며 비디오 플레이어가 단일 광고 만 표시하는 경우를 나타냅니다. VAST 3.0 이전에는 단일 광고 사례 만 개발 가이드 라인에서 고려되었습니다. 자, 두 가지 다른 응답이 가능합니다. 다음 다이어그램은 VAST 응답에서 '<Ad>'요소가 어떻게 표현되는지 보여줍니다.

![<Ad>요소의 표현](https://github.com/gmyou/video/blob/master/asset/wiki/2.2.2.png?raw=true)

VAST 3.0에는 광고에 대한 시퀀스 속성이 추가되었습니다. 위 그림의 오른쪽에있는 두 다이어그램에 표시된 시퀀스 속성을 사용하면 광고 서버가 시퀀스 값에 표시된 순서대로 재생할 Ad Pod로 여러 광고를 게재 할 수 있습니다.

포드는 시퀀스 값없이 포드에서 제외 된 다른 광고와 함께 제공 될 수 있습니다. 이 독립 실행 형 광고는 오른쪽의 다이어그램에 표시된 광고 뷔페의 일부로 간주 될 수 있습니다. 광고 팟을 표시 할 수없는 경우 동영상 플레이어에서 선택할 수 있습니다.

포드의 일부 또는 독립 실행 형 광고 모음과 같은 여러 광고가 VAST 응답에 포함되어있는 경우 동영상 플레이어는 여러 광고를 지원한다고 선언하면 여러 광고 재생을 지원해야합니다. 동영상 플레이어에서 여러 광고와 함께 광고 응답을 표시 할 수없는 경우 광고 리소스를로드하고 오류 코드를 보낼 수 있습니다.

**Note**
> 여러 개의 `<Ad>` 요소가 시퀀스 속성과 함께 제공되는 경우 광고 포드 형식이 지원되면 포드로 표시되어야합니다. 지원되지 않거나 포드를 재생할 수없는 경우 비디오 플레이어는 제공된 오류 추적 URI를 요청해야합니다.
VMAP를 사용할 때 특별한 예외가 존재합니다.

**Ad Attributes**

Two attributes are available for the `<Ad>` elment:

* id: an ad server-defined identifier string for the ad
* sequence: a number greater than zero `(0)` that identifies the sequence in which an ad should play; all
`<Ad>` elements with sequence values are part of a pod and are intended to be played in sequence

**Ad Structure**

각각의`<Ad>`는 다음 도표에서 보여지는 것처럼 하나의`<InLine>`요소 또는`<Wrapper>`요소를 포함합니다.
![Inline와 Wrapper](https://github.com/gmyou/video/blob/master/asset/wiki/2.2.2.2.png?raw=true)

