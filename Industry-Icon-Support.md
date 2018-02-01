## Industry Icon Support
광고 업계의 여러 가지 이니셔티브에는 광고 소재 위에 중첩되어있는 아이콘을 사용하여 소비자와 통신하거나 특정 이니셔티브의 요구 사항을 충족시키는 것과 같은 확장 된 기능을 제공하는 것이 포함됩니다. 종종이 아이콘과 기능은 공급 업체에서 제공 할 수 있으며 반드시 광고 서버에서 게재되거나 광고 소재 자체에 포함되지는 않습니다.

아이콘 사용의 한 가지 예는 온라인 행동 광고 (OBA)에 대한 특정 Digital Advertising Alliance (DAA) 자체 규제 원칙을 준수하는 것입니다. 이 섹션에서는 비디오 플레이어가 일반적인 방식으로 아이콘 사용을 지원하는 방법에 대한 개요를 제공하고 DAA의 광고 옵션 아이콘 (일반적으로 "AdChoices"아이콘)을 구체적인 예로 사용합니다.

### Icon Use Case: AdChoices for Online Behavioral Advertising (OBA)
DAA는 소비자가 소비자의 온라인 행동을 기반으로 맞춤화 된 광고에 대해 더 잘 이해하고 통제 할 수 있도록 노력하는 원칙을 제시합니다. 이 컨트롤은 AdChoices 아이콘 형태로 소비자에게 제공됩니다.이 아이콘은 광고 소재 내부 또는 주변의 눈에 잘 띄는 위치에 표시됩니다. 소비자가 아이콘을 클릭하면 광고를 선택하는 데 사용 된 광고 서버 및 데이터 제공 업체에 대한 정보, OBA에 대해 자세히 알아볼 수있는 옵션 및 향후 OBA 광고를 수신하지 못하도록 선택하는 기능이 제공 될 수 있습니다.

### The `<Icons>` Element
VAST 3.0은 인라인 및 래퍼 광고의 `<Linear>`광고 소재 요소에서 제공되는 `<Icons>` 요소를 도입했습니다.

The following diagram illustrates the general process for how the `<Icons>` element is represented in a VAST response.

![The <Icons> Element](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.3.2.png?raw=true)

이 다이어그램에 표시된 아이콘 공급자 서버는 VAST 응답을 제공하는 서버와 동일 할 수 있지만 일반적으로 자체 시스템에서 아이콘을 제공하는 공급 업체입니다.

`<Icons>`요소가 VAST 응답에 포함되면 동영상 플레이어는 아이콘이 게재되는 선형 광고 상단과 광고가 시작된 후 (예 : 첫 번째 동영상 프레임) 오버레이로 개체를 표시해야합니다 플레이어에 표시됩니다).

**Video Player Implementation Note**
> 공급 업체는 종종 아이콘을 제공하고 게재 된 각 아이콘에 대해 광고 당사자에게 비용을 청구 할 수 있기 때문에 비디오 플레이어는 리소스를 표시 할 수있을 때까지 아이콘 리소스를 미리 가져 오면 안됩니다. 아이콘 리소스를 미리 가져 오면 아이콘 공급자가 아이콘이 표시되지 않았을 때 아이콘보기를 잘못 기록 할 수 있습니다.