# The `<Creatives>` Element

VAST의 광고 소재는 VAST 광고의 일부인 파일입니다. 여러 광고 소재는 선형, 비선형 또는 컴패니언 형태로 제공 될 수 있습니다. 사용자 기기에 가장 적합한 파일을 표시 할 수 있도록 같은 종류의 여러 광고 소재를 다양한 기술 형식으로 제공 할 수도 있습니다 (이 경우 기술 / 기기에 가장 적합한 광고 소재 만 사용 가능). 얼마나 많은 광고 소재 유형이 광고의 일부로 포함되었지만 모든 광고 소재 파일은 일반적으로 동일한 광고 소재 개념을 나타내야합니다.

`<InLine>` 요소 내에 `<Creatives>` 요소가 하나 있습니다. `<Creatives>` 요소는 광고 환경의 일부로 포함될 각 광고 소재의 파일에 대한 세부 정보를 제공합니다. 복수의 `<Creative>`는 `<Creatives>` 요소 내에 중첩 될 수 있습니다. 기본 요소 `<Creatives>`의 복수 철자와 중첩 요소 `<Creative>`의 유일한 철자를 확인하십시오.

중첩 된 `<Creative>` 요소는 `<Linear>`, `<NonLinear>` 또는 `<CompanionAds>` 중 하나를 포함합니다. 섹션 1.2에서는 다양한 광고 유형에 대해 설명합니다.

다음 다이어그램은 무료 컴패니언 광고가 포함 된 선형 광고가 포함 된 `<Creatives>` 요소를 나타냅니다.

![Creative Element](https://github.com/gmyou/video/blob/master/asset/wiki/2.2.6.png?raw=true)

`<Creative>` 요소에는 각 광고 소재가 표시되어야하는 숫자 순서를 식별하는 시퀀스 속성이 포함될 수 있습니다. 예를 들어, 광고가 Linear 소재 다음에 NonLinear 소재를 재생하려고 할 수 있습니다. 이 경우 시퀀스 속성 값은 선형 광고 소재의 경우 1이고 비선형 광고 소재의 경우 2입니다. 시퀀스 값이없는 경우 광고 소재를 순차적으로 표시하는 것은 동영상 플레이어의 재량에 달려 있습니다.

**General Implementation Note**
 
> `<Creative>` 시퀀스 속성은 `<Ad>` 시퀀스 속성과 혼동되어서는 안됩니다. 광고 소재 시퀀스는 단일 광고 내에서 여러 광고 소재의 순서를 식별하며 광고 모음을 정의하지 않습니다. 반대로 `<Ad>` 시퀀스는 여러 광고의 순서를 식별하고 광고 모음을 정의합니다. 광고 모음에 대한 자세한 내용은 2.3.5 절을 참조하십시오.

## Creative Attributes
The following attributes are available for the <Creative> element:
* id: an ad server-defined identifier for the creative
* sequence: the numerical order in which each sequenced creative should display (not to be confused
with the <Ad> sequence attribute used to define Ad Pods)
* adId: identifies the ad with which the creative is served
* apiFramework: the technology used for any included API

## VAST Example: Linear with Companions
다음 예는 XML 형식의 VAST 응답의 기본 구조를 보여줍니다. 이 응답은 Companions가있는 Linear Ad를 나타냅니다. 줄임표 (...)는 누락 된 정보를 나타내며 설명하는 VAST 섹션 만 강조 표시하기 위해이 문서의 예에서 사용됩니다.
```xml
<VAST version=”3.0”>
    <Ad>
        <InLine>
            <AdSystem>My Ad Server</AdSystem>
            <AdTitle>Car Company</AdTitle>
            <Impression>...</Impression>
            <Creatives>
                <Creative>
                    <Linear>...</Linear>
                </Creative>
                <Creative>
                    <CompanionAds>...</CompanionAds>
                </Creative>
            </Creatives>
        </InLine>
      </Ad>
</VAST>
```

## Creative Extensions
When an API framework is needed to execute creative, a `<CreativeExtensions>` element can be added under the `<Creative>`. This extension can be used to load an executable creative with or without using a media file.

A `<CreativeExtension>` element is nested under the `<CreativeExtensions>` (plural) element so that any xml extensions are separated from VAST xml. Additionally, any xml used in this extension should identify an xml name space (xmlns) to avoid confusing any of the xml element names with those of VAST.

The nested `<CreativeExtension>` includes an attribute for type, which specifies the MIME type needed to execute the extension.

The creative attribute, apiFramework, identifies the API needed to execute the creative. If the apiFramework attribute is not specified, the video player may disregard creative. If the Ad cannot be fully executed without it, then the video player may disregard the Ad and use the `<Error>` element (under the `<Ad>` element to notify the ad server that the Ad could not be displayed.