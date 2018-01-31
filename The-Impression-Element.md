## The `<Impression>` Element

VAST 응답의 '<InLine>'요소에는 하나 이상의 '<Impression>'요소가 포함되어 있습니다. 각`<Impression>`요소는 정확히 하나의 자식 CDATA-wrapped URI를 포함한다. 광고 소재에 여러 노출 리소스 파일이 필요한 경우 (예 : 여러 시스템에서 노출을 통보 받기를 원할 때) 각 노출 리소스마다 고유 한 URI가있는 '<Impression> 요소가 포함되어야합니다.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.2.5.3.png?raw=true)

VAST URI 및 잠재적으로 위험한 문자가 포함될 수있는 기타 자유 텍스트 필드는 다음 예와 같이 CDATA 블록에 래핑되어야합니다.:
```xml
<Impression id=”myserver”>
    <![CDATA[
    http://ad.server.com/impression/dot.gif
    ]]> 
</Impression>
```
**Ad Server Implementation Note**
> VAST 문서에 포함 된 잠재적으로 위험한 문자가 포함 된 모든 URI 또는 기타 자유 텍스트 필드는 CDATA 블록으로 묶어야합니다.

## Impression vs. “Start” Event
노출 추적 URI는 광고의 첫 번째 프레임이 표시되는 시점을 추적하는 데 사용해야합니다. 그러나 광고는 여러 광고 소재로 구성 될 수 있습니다. 광고 노출을 추적하는 것 외에도 개별 광고 소재가 시작된 시점을 광고주가 추적하려는 경우 VAST 응답은 추적 할 광고 소재의 `<TrackingEvents>` 요소 아래에 'start'이벤트를 포함해야합니다. 자세한 내용은 섹션 2.3.1 - 2.3.5의 각 관련 광고 형식에 따른 추적 메모를 참조하십시오.