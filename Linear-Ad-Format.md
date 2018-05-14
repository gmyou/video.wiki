# Linear Ad Format
업계에서 가장 많이 사용되는 동영상 광고 유형은 '선형 광고'로, 콘텐츠와 동일한 영역에 표시되지만 콘텐츠와 동시에 표시되지는 않습니다. 사실 동영상 플레이어는 선형 광고를 표시하기 전에 콘텐츠를 중단해야합니다. 선형 광고는 종종 동영상 콘텐츠가 재생되기 직전에 표시됩니다. 이 광고 위치를 '프리 롤'위치라고합니다. 이러한 이유로 선형 광고를 종종 '프리 롤'이라고합니다.

The VAST response structure that represents a Linear Ad is represented in the diagram below.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.1.png?raw=true)

## Linear Elements
A `<Linear>` element has two required child elements, the `<Duration>` and the `<MediaFiles>` element. Additionally four optional child elements are offered: `<VideoClicks>`, `<AdParameters>`, `<TrackingEvents>`, and `<Icons>`.

The following diagram represents the elements that fall directly under the <Linear> element. Elements outlined in red are required.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.1.1.png?raw=true)

## The `<Duration>` Element
The ad duration of a Linear creative is expressed in the `<Duration>` element. Duration is expressed in the “HH:MM:SS.mmm” format (.mmm represents milliseconds and is optional). For example, a 30 second video is represented as follows:
```xml
<Duration>00:00:30</Duration>
```
Or alternately:
```xml
<Duration>00:00:30.000</Duration>
```

The .mmm extension for milliseconds should be used whenever possible to avoid stopping the creative
prematurely.

`<MediaFiles>` 요소에는 여러 가지 <MediaFile> 요소가 포함될 수 있으며 각 요소는 서로 다른 기술이나 장치에 가장 적합합니다. 광고가 여러 동영상 플랫폼에 게재 될 수있는 경우 하나의 플랫폼 (예 : 기기)이 다른 플랫폼에서 필요로하는 형식과 다른 형식으로 미디어 파일을 필요로 할 수 있습니다. 특히, 서로 다른 장치는 서로 다른 인코딩 및 컨테이너와 다른 비트 전송률로 비디오 파일을 표시 할 수 있습니다.

## The `<MediaFiles>` Element
'<MediaFiles>'요소는 하나 이상의 '<MediaFile>'요소를 담는 컨테이너이며, 각 요소는 선형 파일 용으로 다운로드되거나 스트리밍 될 미디어 파일에 CDATA가 래핑 된 URI를 포함합니다. 선형 소재는 일반적으로 동영상 파일이지만 정적 이미지도 사용할 수 있습니다.

`<MediaFiles>`엘리먼트는 여러가지`<MediaFile>`엘리먼트를 포함 할 수있다. 각각의 엘리먼트는 다른 기술이나 디바이스에 가장 적합하다. 광고가 여러 동영상 플랫폼에 게재 될 수있는 경우 하나의 플랫폼 (예 : 기기)이 다른 플랫폼에서 필요로하는 형식과 다른 형식으로 미디어 파일을 필요로 할 수 있습니다. 특히, 서로 다른 장치는 서로 다른 인코딩 및 컨테이너와 다른 비트 전송률로 비디오 파일을 표시 할 수 있습니다.

따라서 플랫폼 간 전달 광고의 경우 VAST 문서에는 대개 다른 컨테이너 - 코덱 버전과 몇 가지 비트 전송률로 된 여러 대체 '<MediaFile>'요소가 포함되어 있습니다. 비디오 플레이어 시스템과 가장 일치하는 미디어 파일 만 표시되어야합니다. 창의적인 콘텐츠는 각 미디어 파일에 대해 동일해야합니다.

**Ad Server Implementation Note**
> 광고가 교차 플랫폼으로 게재되게하려면 광고 서버는 서로 다른 컨테이너 코덱 버전 및 몇 가지 서로 다른 비트 전송률을 가진 여러 대체 `<MediaFile>`요소가 포함 된 VAST 응답을 반환해야합니다.

`<MediaFile>`요소는 비디오 플레이어가 미디어 파일을 선택하여 사용자에게 보여줄 수있는 몇 가지 속성을 가지고있다. 비디오 플레이어는 표시 할 미디어 파일을 하나만 선택해야하며 장치에서 사용자에게 가장 잘 표시되는 장치와 장치의 기존 기능 (비디오 디코더, 네트워크 연결 등)을 선택해야합니다.

## Media File Attributes
The following attributes are available for the <MediaFile> element. 

Required Attributes:

* **delivery**: either “progressive” for progressive download protocols (such as HTTP) or “streaming” for streaming protocols.
* **type**: MIME type for the file container. Popular MIME types include, but are not limited to “video/x- flv” for Flash Video and “video/mp4” for MP4
* ***width**: the native width of the video file, in pixels
* ***height**: the native height of the video file, in pixels


*For media files that have no width and height (such as with an audio-only file), values of “0” are acceptable.

Optional Attributes:

* **codec**: the codec used to encode the file which can take values as specified by RFC 4281: http://tools.ietf.org/html/rfc4281
* **id**: an identifier for the media file
* **bitrate or minBitrate and maxBitrate**: 점진적로드 비디오의 경우 비트 전송률 값은
미디어 파일의 평균 비트 레이트; 그렇지 않으면 minBitrate와 maxBitrate를 함께 사용하여
스트리밍 비디오의 최소 및 최대 비트 전송률 지정
* **scalable**: identifies whether the media file is meant to scale to larger dimensions
* **maintainAspectRatio**:미디어 파일의 종횡비를 표시할지 여부를 나타내는 부울 값
치수는 새 치수로 조정할 때 유지되어야합니다.
* **apiFramework**: identifies the API needed to execute an interactive media file

**Video Player Implementation Note**
 
> 적어도 하나의 파일이 사용자에게 가장 최적으로 표시 될 수 있도록 여러 미디어 파일이 광고 소재 요소에 포함되는 경우가 있습니다. 비디오 플레이어는 표시 할 <MediaFile> 요소를 하나만 선택해야하며 자신의 장치에서 사용자에게 가장 잘 보이는 요소를 선택해야합니다.

> 일부 동영상 플레이어는 사용 가능한 첫 번째 미디어 파일 만보고 표시 할 수없는 경우 광고 소재를 무시하지만 제공되는 첫 번째 미디어 파일은 사용자에게 표시하기에 가장 적합한 미디어 파일이 아닐 수 있습니다. 비디오 플레이어는 표시 할 미디어 파일을 선택하기 전에 모든 미디어 파일을 폴링해야합니다.

## Using Static Image Media Files for Linear Creative
최상의 결과를 얻으려면 선형 광고 스폿에 사용되는 정지 이미지를 비디오 미디어 파일로 트랜스 코딩해야합니다. 그러나 정적 이미지가 선형 소재의 미디어 파일로 제공되면 동영상 플레이어는 '<Duration>'요소가 나타내는 한 이미지를 표시하려고 시도해야합니다. 동영상 플레이어 UI 요소는 광고 재생 중에 동영상 플레이어가 정지되었다고 사용자에게 표시되지 않도록 이미지가 진행 중임을 시청자에게 나타내야합니다. 정적 이미지를 표시 할 수없는 경우 동영상 플레이어는 오류 이벤트 URI를 사용하여 이벤트를 설명하는 오류를 보내야합니다 (오류 405가 가장 적절할 수 있음). 오류 메시지에 대한 자세한 내용은 2.4.2 절을 참조하십시오.