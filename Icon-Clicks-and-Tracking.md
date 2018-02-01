### Icon Clicks and Tracking
비디오 광고 아이콘을 사용하는 프로그램의 공통 목표 중 하나는 소비자에게 정보를 제공하는 것입니다. 이 정보는 아이콘 용으로 구현 된 리소스 파일에 내장되거나 사용자가 아이콘을 클릭 할 때 페이지를 여는 추가 URI가 제공 될 수 있습니다. `<Icon>` 요소에는 사용자가 광고를 클릭했을 때뿐만 아니라 새 창에 정보 페이지를로드하는 데 사용되는 선택적 `<IconClicks>` 요소가 포함됩니다.

`<IconClicks>`요소는 선택 사항이지만, 제공된 경우 정보 페이지에 대한 CDATA- 포장 URI를 포함하는 하나의 `<IconClickThrough>` 요소를 포함해야합니다. 사용자가 아이콘을 클릭하면 동영상 플레이어가이 페이지를 새 창에로드해야합니다. Icon 리소스가 FlashTM과 같은 스크립트 파일이면 리소스 파일은 클릭 세부 정보를 처리 할 수 있으며 `<IconClicks>`요소를 사용할 필요가 없습니다.

선택적으로, `<IconClicks>` 요소는 클릭 추적에 사용되는 하나 이상의 `<IconClickTracking>` 요소를 포함 할 수 있으며, 각 요소는 추적 리소스에 대한 자체 CDATA- 포장 URI를 갖습니다. 사용자가 아이콘을 클릭하면 비디오 플레이어는 새 창에서 `<IconClickThrough>`URI와 `<IconClickTracking>`요소에 대한 추적 리소스를 동시에로드합니다. 다음 예는 `<Icon>`요소가 `<IconClicks>`요소를 사용하는 VAST 응답의 간단한 섹션을 보여줍니다.
```xml
<Icon>
  ...
  <IconClicks>
    <IconClickThrough>
      <![CDATA[http://iconprovider.com/info]>
    </IconClickThrough>
    <IconClickTracking>
      <![CDATA[http://iconprovider.com/click.gif]>
    </IconClickTracking>
  </IconClicks>
</Icon>
```

To track icon views (similar to tracking impressions for ads), the `<Icon>` element provides an optional `<IconViewTracking>` element. This element should contain a CDATA-wrapped URI to a tracking resource that the video player must load only after the icon is visible to the user. If a time offset value is indicated using the offset attribute in the `<Icon>` element, the video player must withhold loading the tracking resource until the time indicated.

The following example focuses on the `<IconViewTracking>` element in a VAST response where the `<Icon>` element includes the offset attribute:
```xml
<Icon [required attributes] offset=”00:00:05”>
  ...
  <IconViewTracking>
    <![CDATA[http://iconprovider.com/view.gif]>
  </IconViewTracking>
</Icon>
```

위의 예에서`<IconViewTracking>`요소에 대한 추적 리소스는 아이콘이 표시된 광고 소재가 사용자에게 표시 된 후 5 초가 경과 할 때까지로드되어서는 안됩니다.

### Precedence and Conflict Management:
광고가 전달 체인을 통과함에 따라 회사는 래퍼 응답에 자체 Icon 요소를 포함 할 수 있습니다. 때로는 이러한 여러 아이콘 요소가 모두 동일한 프로그램에 사용되며 동영상 플레이어는 하나의 아이콘 만 표시하도록 결정해야합니다. 아이콘 요소가 둘 이상의 프로그램을 나타내는 경우 각 프로그램의 아이콘 하나가 표시되어야합니다.

비디오 플레이어는 자체 비즈니스 규칙을 사용하여 특정 프로그램 권장 사항과 함께 표시 할 아이콘을 결정할 수 있습니다. 예를 들어 여러 AdChoices 아이콘이 제공되는 경우 DAA 프로그램 권장 사항은 광고 소재와 가장 가까운 아이콘을 선택하는 것입니다. 여러 AdChoices 아이콘이 게재 될 때 AdChoices 프로그램을 준수하려면 동영상 플레이어가 광고 소재에 가장 가까운 아이콘을 선택해야합니다.

표시 할 아이콘을 선택하는 데 다른 규칙이 적용되지 않으면 동영상 플레이어는 광고 소재에서 가장 가까운 아이콘을 선택해야합니다. 즉, `<Icon>`요소가 인라인 광고에 포함되면 해당 아이콘이 광고 소재에서 가장 가까운 아이콘입니다. 그러나 인라인 광고에 `<Icon>` 요소가 없지만 래퍼 체인의 마지막 래퍼 광고에 `<Icon>`요소가 포함 된 경우 마지막 래퍼 광고의 아이콘이 광고 소재와 가장 가까운 아이콘입니다.

둘 이상의 아이콘 프로그램의 여러 아이콘이 래퍼 광고 체인에 포함되어있는 경우 동영상 플레이어는 각 프로그램의 어떤 아이콘을 표시할지 결정해야합니다. 동영상 플레이어는 자체 비즈니스 규칙을 사용할 수 있습니다. 그러나 아이콘이 서로 겹치지 않아야합니다. 모든 프로그램 아이콘이 동일한 'x 위치'와 '위치'값을 사용하면 동영상 플레이어는 '너비'및 '높이'속성 값을 사용하여 광고 소재의 표시 영역을 기준으로 좌표를 오프셋 할 수 있습니다.

**Video Player Implementation Note**
> A video player may not be able to display an Icon but should make every attempt to do so.

### cons in NonLinear and Companion Ads
`<NonLinearAds>`와`<CompanionAds>`의 기존 VAST 요소는 각각`<NonLinear>`또는`<Companion>`요소를 각각 포함 할 수 있습니다. 광고 서버는 `<Icon>`요소를 사용하십시오.

The following example of a creative element shows how an industry icon can be implemented for
NonLinear ads:

```xml
<Creative>
  <NonLinearAds>
    <NonLinear>
      <!--link to NonLinear creative-->
    </NonLinear>
    <NonLinear>
      <!--link to industry icon--> 
    </NonLinear>
  </NonLinearAds> 
</Creative>
```