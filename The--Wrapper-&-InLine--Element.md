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
