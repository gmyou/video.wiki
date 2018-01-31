## The Optional <VideoClicks> Element
A `<Linear>` element may optionally contain a `<VideoClicks>` element, which is used to specify what the video player should do if the user clicks directly within the video player frame while the ad is being displayed. If a `<VideoClicks>` element is provided, it must contain a single child `<ClickThrough>` element, and optionally contain one or more child `<ClickTracking>` and `<CustomClick>` elements. The structure for the `<VideoClicks>` element and its nested elements is represented in the diagram below.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.1.6.png?raw=true)

The `<ClickThrough>` element is used to provide a clickthrough for the media file if the media file cannot provide its own. The clickthrough URI provided is for the video player to open in a new web browser window when the user clicks the ad. The URI typically redirects the user to a page on the Advertiser’s site.

The optional `<ClickTracking>` element is used to track the clickthrough when the creative file handles the clickthrough, and the `<CustomClick>` element is used to track other non-clickthrough clicks in the Linear creative.

**Video Player Implementation Note**
> If the <ClickThrough> element is present, the video player must load the nested URI in a web browser window when the user clicks on the video creative.

Other optional child elements of the `<Linear>` element are the `<AdParameters>` element, used for executable creative, and the `<TrackingEvents>` element. The `<AdParameters>` element is described in section 2.3.1.9, and the `<TrackingEvents>` element is described in section 2.3.1.7.

## Tracking Linear Creative
A critical function of the video player, when requesting and displaying VAST ads from ad servers, is to send tracking information back to the ad server(s) exactly as specified in the VAST document. Failure to send accurate tracking data renders inconsistent results between video player and ad server counts.

Tracking information for the Linear creative is specified in two places: in the <VideoClicks> and <TrackingEvents> elements (both optional elements nested directly under the `<Linear>` element). The <VideoClicks> element is described in the previous section.
The `<TrackingEvents>` element may contain one or more `<Tracking>` elements. An event attribute for the <Tracking> element enables ad servers to include individual tracking URIs for events they want to track. The event attribute is represented in the following example of a partial VAST response:
```xml
<TrackingEvents>
  <Tracking event=”firstQuartile”>
    <![CDATA[http://adserver.com/firstQuartilePixel.gif]>
  </Tracking>
</TrackingEvents>
```
If present, video players must send a request to the tracking URI in a `<Tracking>` event when the corresponding event occurs in the playback of the Linear creative. If the `<Tracking>` element for a particular event is not provided then no action is expected of the video player.

**General Implementation Note** 
> Some of the tracking events offered in VAST 3.0 are new and not covered by the metrics defined in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions document. No conflict should exist between metrics described in the two documents, but VAST 3.0 offers more options for tracking and applies (as of the release of the this document) only to VAST 3.0.

The `<Tracking>` event types are as follows:
* creativeView: not to be confused with an impression, this event indicates that an individual creative portion of the ad was viewed. An impression indicates the first frame of the ad was displayed; however an ad may be composed of multiple creative, or creative that only play on some platforms and not others. This event enables ad servers to track which ad creative are viewed, and therefore, which platforms are more common.
* start: this event is used to indicate that an individual creative within the ad was loaded and playback began. As with creativeView, this event is another way of tracking creative playback.
* firstQuartile: the creative played for at least 25% of the total duration.
* midpoint: the creative played for at least 50% of the total duration.
* thirdQuartile: the creative played for at least 75% of the duration.
* complete: The creative was played to the end at normal speed.
* mute: the user activated the mute control and muted the creative.
* unmute: the user activated the mute control and unmuted the creative.
* pause: the user clicked the pause control and stopped the creative.
* rewind: the user activated the rewind control to access a previous point in the creative timeline.
* resume: the user activated the resume control after the creative had been stopped or paused.
* **fullscreen: the user activated a control to extend the video player to the edges of the viewer’s
screen.
* **exitFullscreen: the user activated the control to reduce video player size to original dimensions.
* **expand: the user activated a control to expand the creative.
* **collapse: the user activated a control to reduce the creative to its original dimensions.
* *acceptInvitationLinear: the user activated a control that launched an additional portion of the creative. The name of this event distinguishes it from the existing “acceptInvitation” event described in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions, which defines the “acceptInivitation” metric as applying to non-linear ads only. The “acceptInvitationLinear” event extends the metric for use in Linear creative.
* *closeLinear: the user clicked the close button on the creative. The name of this event distinguishes it from the existing “close” event described in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions, which defines the “close” metric as applying to non-linear ads only. The “closeLinear” event extends the “close” event for use in Linear creative.
* *skip: the user activated a skip control to skip the creative, which is a different control than the one used to close the creative.
* *progress: the creative played for a duration at normal speed that is equal to or greater than the value provided in an additional attribute for offset. Offset values can be time in the format HH:MM:SS or HH:MM:SS.mmm or a percentage value in the format n%. Multiple progress events with different values can be used to track multiple progress points in the Linear creative timeline.

*Metrics introduced in VAST 3.0.

**The expand and collapse metrics described in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions are used to track when the video player itself is expanded to fullscreen and collapse from fullscreen to its original size. To remain compliant with the 2008 guidelines, these metrics should be used accordingly. In VAST 3.0, the metrics fullscreen and exitFullscreen can be used, leaving expand and collapse to track creative behavior rather than video player behavior. To use fullscreen and exitFullscreen while maintaining compliancy with the 2008 guidelines, use a common tracking URI for both fullscreen and expand and another common URI for exitFullscreen and collapse.

**Video Player Implementation Note**
> If one or more `<Tracking>` elements are present in a creative, the video player must request the tracking resource from the URI identified in the relevant `<Tracking>` element for all tracking events when the corresponding event occurs in the playback of the creative.

> If `<ClickTracking>` elements are present, the video player must request the tracking resource from the supplied URI when the user clicks the creative. Multiple `<ClickTracking>` URIs must be requested simultaneously (or as close in time as possible) when the user clicks the creative.