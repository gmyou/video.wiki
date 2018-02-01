### Attributes for the `<Icon>` Element
`<Icons>`요소는 아이콘과 관련된 여러 업계 이니셔티브를 지원하도록 설계되었습니다. VAST 3.0 출시 당시 미국에서 가장 인기있는 프로그램은 AdChoices 프로그램이었습니다. 그러나 다른 프로그램이 존재하며 향후 프로그램이 개발 될 수 있습니다.

여러 아이콘 프로그램을 지원하기 위해, <Icons> 요소는 여러 개의 <Icon> 요소를 포함 할 수 있습니다. 각 <Icon> 요소에는 여러 아이콘이 포함되어있을 때 아이콘을 표시하는 방법과 동일한 프로그램의 여러 아이콘이 광고와 함께 게재 될 때 수행 할 작업을 동영상 플레이어에 알리는 속성이 있습니다 (래퍼 광고 체인에 각각 포함됨 자신의 아이콘). 우선 순위 및 아이콘 충돌 처리에 대한 자세한 내용은 2.4.3.6 절을 참조하십시오. 필수 속성은 프로그램, 크기 및 표시 위치를 나타냅니다. 추가 옵션 속성을 사용하면 비디오 플레이어에 대한 다른 세부 정보를 사용할 수 있습니다.

The following <Icon> element attributes are required:

* **program**: 아이콘이 지원하는 업계 이니셔티브를 식별합니다. 여러 프로그램의 아이콘 요소가 래퍼 광고 체인에서 게재되면 동영상 플레이어는이 정보를 사용하여 각 프로그램에서 하나의 아이콘 만 표시합니다.
* **height**: The height (in pixels) of the icon to be overlaid on the Ad.
* **width**: The width (in pixels) of the icon to be overlaid on the Ad.
* **xPosition**: 동영상 플레이어에서 왼쪽 상단을 배치 할 때 사용하는 가로 맞춤 위치 (픽셀 단위)입니다.
광고 표시 영역을 기준으로 한 아이콘의 모서리 (동영상 플레이어 표시 영역 일 필요는 없음). 허용되는 값은 "왼쪽", "오른쪽"또는 숫자 값 (픽셀)입니다. 값 "0"은 광고 표시 영역의 가장 왼쪽 지점입니다.
* **yPosition**: 동영상 플레이어가 광고 표시 영역 (동영상 플레이어 표시 영역 일 필요는 없음)을 기준으로 아이콘의 왼쪽 상단 모서리를 배치하는 데 사용하는 세로 맞춤 위치 (픽셀 단위)입니다. 허용되는 값은 "top", "bottom"또는 숫자 값 (픽셀 단위)입니다. '0'값은 광고 표시 영역의 최상위 지점입니다.

xPosition 및 yPosition 속성은 아이콘의 표시 영역을 기준으로 아이콘의 위치를 지정하는 데 사용됩니다 (전체 동영상 플레이어 표시 영역 일 필요는 없음). 동영상 플레이어의 크기를 조정하면이 값을 사용하여 광고의 새로운 표시 영역을 기준으로 아이콘의 위치를 변경해야합니다.

The following `<Icon>` element attributes are optional:

* **apiFramework**: The API needed to execute the Icon creative, if applicable.
* **offset**: 동영상 플레이어가 표시되어야하는 시작 시간 (HH : MM : SS 또는 HH : MM : SS.mmm 형식)
아이콘. 표시된 시간은 아이콘과 연결된 `<Linear>`광고 소재가 첫 번째 인 때부터 오프셋됩니다
사용자에게 표시됩니다.
* **duration**: 동영상 플레이어 (예 : HH : MM : SS 또는 HH : MM : SS.mmm 형식)의 시간
아이콘이 표시되어야합니다. 동영상 플레이어가 없으면 광고가 표시되는 동안 또는 사용자가 광고 나 아이콘과 상호 작용할 때까지 아이콘을 표시해야합니다.

**Video Player Implementation Note**
> The video player should display the icon element for as long as the ad is displayed or until the user interacts with ad or the icon. If the duration attribute is included, then the icon should be displayed for the duration indicated.

### Structure of the `<Icons>` Element
`<Icons>`요소는 하나 이상의`<Icon>`요소를 담는 컨테이너입니다. 각각의`<Icon>`요소는`<StaticResource>`,`<IFrameResource>`,`<HTMLResource> '중 하나 인 자원 요소를 포함해야합니다. resource 요소는 아이콘 리소스 파일에 대한 URI를 포함하는 CDATA 요소를 포함해야합니다. 아이콘 공급자가보기 및 클릭을 추적 할 수 있도록 선택적 추적 요소도 제공됩니다.

The following diagram illustrates the structure of the `<Icon>` element. Dashed connector lines represent optional elements.

![Structure of the <Icons> Element](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.3.4.png?raw=true)

