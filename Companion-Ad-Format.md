# Companion Ad Format
선형 광고는 컴패니언 광고 (게시자 페이지의 동영상 플레이어 외부에서 게재되는 광고)와 함께 제공되는 경우가 많습니다. 이러한 광고는 종종 동영상 콘텐츠 앞에 배치 된 선형 광고로 게재되기 때문에이 형식을 일반적으로 '컴패니언을 사용한 프리 롤'이라고합니다. VAST 3.0 이상에서는 VAST 규격 동영상 플레이어가이 형식을 지원할지 또는 아니.

컴패니언 광고는 일반적으로 선형 또는 비선형 광고없이 게재되며 일반적으로 선형 광고와 함께 게재됩니다.

The VAST response for a Linear Ad with Companions contains both a `<Linear>` creative and a `<CompanionAds>` creative, as represented in the following example:

```xml
... 
<InLine>
  <Creatives>
    <Creative>
      <Linear>...</Linear>
    </Creative>
    <Creative>
      <CompanionAds>
        <Companion>...</Companion>
      </CompanionAds>
    </Creative>
  </Creatives>
</InLine>
...
```

## Companion Ad Structure
`<Linear>`와`<NonLinear>`요소와는 달리, <CompanionAds> 요소는 하나 이상의 Companion 광고를 포함 할 수 있습니다. 각 Companion은 자체 <Companion> 요소 내에 있습니다.
다음 다이어그램은 선형 및 컴패니언 광고 소재가 포함 된 VAST 인라인 광고의 구조를 보여줍니다.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.3.1.png?raw=true)

각 <Companion> 요소는 <StaticResource>, <IFrameResource> 또는 <HTMLResource> 중 하나 일 수있는 리소스 파일을 하나 이상 지정해야합니다. 사용 된 리소스는 광고 소재 파일의 형식을 식별하고 파일에 CDATA로 랩핑 된 URI를 제공합니다.

## Companion Resource Elements
Companion resource types are described below:
* **StaticResource**: creativeType에 대한 속성을 사용하여 광고 소재 리소스 플랫폼을 식별하는 비 -HTML 소재를 설명합니다. 동영상 플레이어는 creativeType 정보를 사용하여 리소스를 표시하는 방법을 결정합니다.
  * **Image/gif, image/jpeg, image/png**: displayed using the HTML tag `<img>` and the resource URI as the src attribute.
  * **Application/x-javascript**: displayed using the HTML tag `<script>` and the resource URI as the src attribute.
  * **application/x-shockwave-flash**: displayed using a FlashTM player
* **IFrameResource**: Describes a resource that is an HTML page that can be displayed within an
Iframe on the publisher’s page.
* **HTMLResource**: 게시자의 사이트에 직접 삽입되는 HTML 코드의 '스 니펫'을 설명합니다.
HTML 페이지 코드.

VAST 3.0은 하나의`<Companion> '요소에 여러 리소스 파일을 허용합니다. 비디오 플레이어는 표시 할 가장 적절한 파일을 찾으려면 각 <Companion> 요소의 리소스 파일을 폴링해야합니다.

다음 다이어그램은 두 개의 리소스 파일이있는`<Companion>`요소를 보여줍니다. 동영상 플레이어는 제공된 가장 적합한 리소스 파일을 사용하여 컴패니언 광고 소재를 표시해야합니다.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.3.2.png?raw=true)

**Video Player Implementation Note**
 
> 이제 VAST 3.0은 하나의 `<Companion>` 요소에 대해 여러 자원 요소를 허용합니다. 동영상 플레이어는 `<Companion>` 요소를 폴링하여 표시 할 가장 적합한 광고 소재를 찾습니다. 예를 들어 콘텐츠 게시자가 html 리소스 파일을 수락하면 동영상 플레이어는 사용 가능한 리소스 파일 중에서 `<Companion>`에 있는 `<HTMLResource>` 요소를 찾아야합니다.
VAST의 이전 버전에서는 각 `<Companion>` 요소에 대해 하나의 리소스 파일 만 허용되었습니다. 이것은 중요한 변화이며 주목해야합니다.

The following VAST example is a sample of a `<Companion>` element with multiple resource files:
```xml
<CompanionAds required=”all”>
 <Companion id=1>
  <StaticResource type=”image/jpg”><![CDATA[http://AdServer.com/companion1.jpg]></StaticResource>
  <HTMLResource><!CDATA[http://AdServer.com/companion1.html]> </HTMLResource>
 </Companion>
 <Companion id=2>
  <StaticResource type=”image/jpg”><![CDATA[http://AdServer.com/companion2.jpg]></StaticResource>
  <HTMLResource><!CDATA[http://AdServer.com/companion2.html]> </HTMLResource>
 </Companion>
</CompanionAds>
```