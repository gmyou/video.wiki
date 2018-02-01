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

<MediaFiles> 요소에는 여러 가지 <MediaFile> 요소가 포함될 수 있으며 각 요소는 서로 다른 기술이나 장치에 가장 적합합니다. 광고가 여러 동영상 플랫폼에 게재 될 수있는 경우 하나의 플랫폼 (예 : 기기)이 다른 플랫폼에서 필요로하는 형식과 다른 형식으로 미디어 파일을 필요로 할 수 있습니다. 특히, 서로 다른 장치는 서로 다른 인코딩 및 컨테이너와 다른 비트 전송률로 비디오 파일을 표시 할 수 있습니다.

## The <MediaFiles> Element
'<MediaFiles>'요소는 하나 이상의 '<MediaFile>'요소를 담는 컨테이너이며, 각 요소는 선형 파일 용으로 다운로드되거나 스트리밍 될 미디어 파일에 CDATA가 래핑 된 URI를 포함합니다. 선형 소재는 일반적으로 동영상 파일이지만 정적 이미지도 사용할 수 있습니다.

`<MediaFiles>`엘리먼트는 여러가지`<MediaFile>`엘리먼트를 포함 할 수있다. 각각의 엘리먼트는 다른 기술이나 디바이스에 가장 적합하다. 광고가 여러 동영상 플랫폼에 게재 될 수있는 경우 하나의 플랫폼 (예 : 기기)이 다른 플랫폼에서 필요로하는 형식과 다른 형식으로 미디어 파일을 필요로 할 수 있습니다. 특히, 서로 다른 장치는 서로 다른 인코딩 및 컨테이너와 다른 비트 전송률로 비디오 파일을 표시 할 수 있습니다.

따라서 플랫폼 간 전달 광고의 경우 VAST 문서에는 대개 다른 컨테이너 - 코덱 버전과 몇 가지 비트 전송률로 된 여러 대체 '<MediaFile>'요소가 포함되어 있습니다. 비디오 플레이어 시스템과 가장 일치하는 미디어 파일 만 표시되어야합니다. 창의적인 콘텐츠는 각 미디어 파일에 대해 동일해야합니다.

**Ad Server Implementation Note**
> For ads to be delivered cross-platform, the ad server should return a VAST response containing multiple alternative `<MediaFile>` elements, each with different container- codec versions and at a few different bitrates.

The `<MediaFile>` element also has several attributes that the video player uses to select a media file to display to the user. The video player must choose only one media file to display, and should choose the one that will display best to the user on his or her device and with the devices existing capabilities (video decoder, network connection, etc.).

## Media File Attributes
The following attributes are available for the <MediaFile> element. 

Required Attributes:

* delivery: either “progressive” for progressive download protocols (such as HTTP) or “streaming” for streaming protocols.
* type: MIME type for the file container. Popular MIME types include, but are not limited to “video/x- flv” for Flash Video and “video/mp4” for MP4
* *width: the native width of the video file, in pixels
* *height: the native height of the video file, in pixels


*For media files that have no width and height (such as with an audio-only file), values of “0” are acceptable.

Optional Attributes:

* codec: the codec used to encode the file which can take values as specified by RFC 4281: http://tools.ietf.org/html/rfc4281
* id: an identifier for the media file
* bitrate or minBitrate and maxBitrate: for progressive load video, the bitrate value specifies the
average bitrate for the media file; otherwise the minBitrate and maxBitrate can be used together to
specify the minimum and maximum bitrates for streaming videos
* scalable: identifies whether the media file is meant to scale to larger dimensions
* maintainAspectRatio: a Boolean value that indicates whether aspect ratio for media file
dimensions should be maintained when scaled to new dimensions
* apiFramework: identifies the API needed to execute an interactive media file

**Video Player Implementation Note**
 
> Multiple media files are often included in creative elements in order to ensure that at least one of the files can display most optimally to the user. The video player is required to choose only one <MediaFile> element to display, and should choose the one that will display best to the user on his or her device.

> Some video players may only look at the first media file available and disregard the creative when it can’t be displayed, but the first media file provided may not be most appropriate media file for display to the user. The video player should poll all media files before choosing one to display.

## Using Static Image Media Files for Linear Creative
For best results, static images used in Linear Ad spots should be transcoded as a video media file. However, when a static image is offered as the media file for Linear creative, video players should attempt to display the image for as long as the `<Duration>` element indicates. Video Player UI elements should indicate to viewers that the image is progressing in order to avoid appearing to the user that the video player has frozen during ad play. If the static image cannot be displayed, then the video player should use the error event URI to send an error that describes the event (error 405 may be the most appropriate). See section 2.4.2 for details on error messages.