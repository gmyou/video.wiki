# Linear Ad Format
The most common type of video advertisement trafficked in the industry is a “linear ad”, which is an ad that displays in the same area as the content but not at the same time as the content. In fact, the video player must interrupt the content before displaying a linear ad. Linear ads are often displayed right before the video content plays. This ad position is called a “pre-roll” position. For this reason, a linear ad is often called a “pre-roll.”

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

A `<MediaFiles>` element may contain multiple `<MediaFile>` elements (described in the next section), each of which must be of the duration defined in the Linear duration element. Minor variations resulting from the transcoding process are acceptable.

## The <MediaFiles> Element
The `<MediaFiles>` element is a container for one or more `<MediaFile>` elements, each of which contains a CDATA-wrapped URI to the media file to be downloaded or streamed for the Linear creative. Linear creative are typically video files, but static images may also be used.

A `<MediaFiles>` element may contain multiple `<MediaFile>` elements, each one best suited to a different technology or device. When an ad may be served to multiple video platforms, one platform (i.e. device) may need the media file in a different format than what another platform needs. More specifically, different devices are capable of displaying video files with different encodings and containers, and at different bitrates.

Thus, for ads delivered cross-platform, the VAST document usually contains multiple alternative `<MediaFile>` elements, each with different container-codec versions and at a few different bitrates. Only the media file best matched to the video player system should be displayed. The creative content should be the same for each media file.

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