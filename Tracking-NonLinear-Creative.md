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