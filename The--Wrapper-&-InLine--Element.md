# The `<Wrapper>` Element

'<Wrapper>'요소는 벤더 광고 서버 (종종 타사 광고 서버라고 함)에 대한 URI 참조를 포함합니다. 대상 광고 서버는 VAST의 <InLine> 광고 요소 내에 광고 파일을 제공하거나 다른 광고 서버를 가리키는 보조 래퍼 광고를 제공 할 수 있습니다. 결국 광고 공급 체인의 최종 광고 서버에는 광고를 표시하는 데 필요한 모든 파일이 포함되어야합니다. 래퍼 광고에 대한 자세한 내용은 2.4.1 절을 참조하십시오.

# The `<InLine>` Element

광고 공급 체인의 마지막 광고 서버는 '<InLine>'요소를 제공합니다. <InLine> 요소의 중첩 된 요소에는 광고를 표시하는 데 필요한 모든 파일과 URI가 있습니다.

## Required InLine Elements

`<InLine>`요소에 직접 포함되는 요소는 다음과 같습니다.

* `<AdSystem>`: the name of the ad server that returned the ad
* `<AdTitle>`: the common name of the ad
* `<Impression>`: 비디오 플레이어가 비디오 플레이어를 추적하는 리소스 파일로 향하는 URI 광고의 첫 번째 프레임이 표시 될 때 요청해야합니다.
* `<Creatives>`: the container for one or more `<Creative>` elements

Thus far, the VAST response structure can be represented as follows:

![Required InLine Elements](https://github.com/gmyou/video/blob/master/asset/wiki/2.2.4.1.png?raw=true)

## Optional InLine Elements

The following may also be contained within the <InLine> element, but these elements are optional:

* `<Description>`: a string value that provides a longer description of the ad.
* `<Advertiser>`: 광고 게재 당사자가 정의한 광고주의 이름 이 요소는
광고주 경쟁 업체와의 광고 게재를 방지하는 데 사용됩니다. 광고 게재 당사자와 게시자는이 요소 내에서 제공된 값을 해석하는 방법을 식별해야합니다. 선택 요소와 마찬가지로 동영상 플레이어도 지원하지 않아도됩니다.
* `<Survey>`: 설문 조사 업체의 URI, 설문 조사, 추적 픽셀 또는 설문 조사와 관련이있는 URI. 여러 개의 측량 요소가 제공 될 수 있습니다. type 속성은 제공되는 MIME 유형을 지정하는 데 사용할 수 있습니다. 예를 들어, 속성은 `type = "text / javascript"`로 설정 될 수 있습니다. 교차 도메인 문제가 발생하지 않는 한 VAST 응답에 설문 조사를 동적으로 삽입 할 수 있습니다.
* `<Error>`: a URI representing an error-tracking pixel; this element can occur multiple times. Errors are defined in section 2.4.2.3.
* `<Pricing>`: 실시간 입찰 (RTB) 시스템에서 사용할 수있는 가격을 나타내는 값을 제공합니다. VAST는 다른 방법이 있기 때문에 RTB를 처리하도록 설계되지 않았지만 필요한 경우 맞춤형 솔루션을 위해이 요소가 제공됩니다. 사용되는 경우 다음 두 가지 속성을 식별해야합니다.:
    * model: identifies the pricing model as one of “CPM”,“CPC”,“CPE”,or“CPV”.
    * currency: the 3-letter ISO-4217 currency symbol that identifies the currency of the value
provided (i.e. USD, GBP, etc....)
> 제공된 값을 난독 화 / 인코딩하려면 게시자와 광고주가 적절한 메커니즘을 협상해야합니다. Wrappers 체인에 VAST 래퍼의 일부로 포함 된 경우 첫 번째 래퍼에서 제공되는 값만 고려해야합니다.
* `<Extensions>`: 광고 서버에서 정의한 맞춤 확장의 XML 노드입니다. VAST 요소와 사용자 정의 XML 요소를 구분하는 데 사용하려면 <Extensions> 아래에 사용자 정의 요소를 중첩해야합니다. 다음 예제에서는 Extension 요소 내에 사용자 정의 xml 요소를 포함합니다.
```xml
<Extensions> <CustomXML>...</CustomXML></Extensions>
```
