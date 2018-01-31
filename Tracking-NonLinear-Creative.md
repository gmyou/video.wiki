## Tracking NonLinear Creative
A critical function of the video player, when requesting and displaying VAST ads from ad servers, is to send tracking information back to the ad server(s) exactly as specified in the VAST document. Failure to send accurate tracking data renders inconsistent results between video player and ad server counts.

The tracking element structure for a NonLinear creative is illustrated in a diagram under section 2.3.4. Note that `<TrackingEvents>` are offered at the same level as the `<NonLinear>` element. This structure means that tracking elements are potentially applied to multiple `<NonLinear>` elements. Typically, only one `<NonLinear>` element is chosen by the video player to display. The other `<NonLinear>` elements may be provided to offer multiple formats for the video player to choose from. However, if multiple `<NonLinear>` creative are displayed, the tracking events must be triggered when the associated event occurs in either or both NonLinear creative.

**Tracking Clickthrough Activity in a NonLinear Static Image Creative**
A `<NonLinearClickThrough>` element is provided to enable a clickthrough on NonLinear creative served in the `<StaticResource>` element. Since other creative resource types can implement their own clickthrough within the creative, the `<NonLinearClickThrough>` element should only be used to provide clickthroughs for static resource files. The NonLinear clickthrough URI can also be used to track the click in most cases.

When the ad unit handles the clickthrough using an API such as VPAID, tracking the clickthrough can be done using the `<NonLinearClickTracking>` element. See section 2.2.5.2 for details about when to use the clickthrough and clicktracking elements.

**NonLinear Tracking Events**
The <TrackingEvents> element may contain one or more `<Tracking>` elements. An event attribute for the <Tracking> element enables ad servers to include tracking URIs for events they want to track. The event attribute is represented in the following example of a partial VAST response:
```xml
<TrackingEvents>
  <Tracking event=”firstQuartile”>
    <![CDATA[http://adserver.com/firstQuartilePixel.gif]>
  </Tracking>
</TrackingEvents>
```
If present, video players send a request to the URI in a <Tracking> event when the corresponding event occurs in the playback of the Linear creative. If the `<Tracking>` element for a particular event is not provided then no action is expected of the video player.

**General Implementation Note**
> Some of the tracking events offered in VAST 3.0 are new and not covered by the metrics defined in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions document. No conflict should exist between metrics described in the two documents, but VAST 3.0 offers more options for tracking and apply (as of the release of the this document) only to VAST 3.0.

The <Tracking> event types are as follows:
* **creativeView**: not to be confused with an impression, this event indicates that an individual creative portion of the ad was viewed. An impression indicates the first frame of the ad was displayed; however an ad may be composed of multiple creative, or creative that only play on some platforms and not others. This event enables ad servers to track which creative are being viewed, and therefore, which platforms are more common.
* ✝**start**: this event is used to indicate that an individual creative within the ad was loaded and playback began. As with creativeView, this event is another way of tracking creative playback.
* ✝**firstQuartile**: the creative played for at least 25% of the total duration.
* ✝**midpoint**: the creative played for at least 50% of the total duration.
* **thirdQuartile**: the creative played for at least 75% of the duration.
* ✝**complete**: the creative played to the end at normal speed.
* ✝**mute**: the user activated the mute control and muted the creative.
* ✝**unmute**: the user activated the mute control and unmuted the creative.
* ✝**pause**: the user clicked the pause control and stopped the creative.
* ✝**rewind**: the user activated the rewind control to access a previous point in the creative timeline.
* ✝**resume**: the user activated the resume control after the creative had been stopped or paused.
* ****fullscreen**: the user activated a control to extend the video player to the edges of the viewer’s
screen.
* ****exitFullscreen**: the user activated the control to reduce video player size to original dimensions.
* **expand**: the user activated a control to expand the creative.
* **collapse**: the user activated a control to reduce the creative to its original dimensions.
* **acceptInvitation**: the user activated a control that launched an additional portion of the creative.
* **close**: the user clicked the close button on the creative.
* ***progress**: the creative played for a duration at normal speed that is equal to or greater than the value provided in an additional attribute for offset. Offset values can be time in the format HH:MM:SS or HH:MM:SS.mmm or a percentage value in the format n%. Multiple progress events with different values can be used to track multiple progress points in the Linear creative timeline.

* Metrics introduced in VAST 3.0.
** The expand and collapse metrics described in the 2008 IAB Digital Video In-Stream Ad Metrics Definitions are used to track when the video player itself is expanded to fullscreen and collapse from fullscreen to its original size. To remain compliant with the 2008 guidelines, these metrics should be used accordingly. In VAST 3.0, the metrics fullscreen and exitFullscreen can be used, leaving expand and collapse to track creative behavior rather than video player behavior. To use fullscreen and exitFullscreen while maintaining compliancy with the 2008 guidelines, use a common tracking URI for both fullscreen and expand and another common URI for exitFullscreen and collapse.
✝ As described by the 2008 IAB Digital Video In-Stream Ad Metrics Definitions document, these metrics apply only to the linear portion of an ad launched by a non-linear ad and does not apply to the non- linear ad itself.

**Video Player Implementation Note**
> If one or more `<Tracking>` elements are present in a creative, the video send requests to the URI identified in the relevant `<Tracking>` element when the corresponding event occurs in the playback of the creative. When multiple tracking events of the same type are present, requests must be sent simultaneously (or as close in time as possible) to the URI provided when the corresponding event occurs.