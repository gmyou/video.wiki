Skippable Linear creative are creative that users can choose to skip, typically after a prescribed number of seconds have passed. Skippable creative create a better user experience, result in lower abandonment rates for publishers, and support a business model where publishers and advertisers can negotiate billing based on creative played to completion. In support of creative that can be skipped, VAST 3.0 introduces the following features:

* skipoffset attribute for the `<Linear>` element
* skip event
* progress event

## Skipoffset Attribute
To specify that a Linear creative can be skipped, the ad server must include the skipoffset attribute in the `<Linear>` element. The value for skipoffset is a time value in the format HH:MM:SS or HH:MM:SS.mmm or a percentage in the format n%. The .mmm value in the time offset represents milliseconds and is optional. This skipoffset value indicates when the skip control should be provided after the creative begins playing.

Time skipoffset: The following example provides a skipoffset of :05 seconds.
```xml
<Creative>
  <Linear skipoffset=”00:00:05”>...</Linear>
</Creative>
```
Percentage skipoffset: The following example provides a skipoffset of 10%.
```xml
<Creative>
  <Linear skipoffset=”10%”>...</Linear>
</Creative>
```
Video content publishers and advertisers should negotiate an acceptable skipoffset value. The video player should request the error tracking resource from the URI provided when a creative includes an unacceptable skipoffset value.

Video players that support ads that the user can skip must provide a “skip” control in the interface at the time indicated by an acceptable skipoffset value. If no skipoffset value is provided, then the creative is considered a standard Linear creative and may be handled as such.

The UI design for skip controls is left to the discretion of the publisher and can be negotiated with the advertiser.

## Skip Event
The skip event is provided to support tracking Linear creative that is skipped and is only available for Linear creative. When the user skips a Skippable creative, the video player must request the tracking resource from the skip event URI provided.

The following example provides a tracking URI for the skip event in a VAST 3.0 response:
```xml
<TrackingEvents>
  <Tracking event="skip">
    <![CDATA[ http://ad.server.com/skip/dot.gif ]]>
  </Tracking>
</TrackingEvents>
```
The skip event should not be confused with the close event. The close event should only be triggered if the user takes action to close the player or the window. The skip event, on the other hand, is triggered when a specific skip control is activated.

## Progress Event
Whether or not an ad is skipped, advertisers and publishers need the flexibility to negotiate when a Skippable Linear creative counts as a view. For example, some vendors who support skippable ads may count a view when at least 30 seconds of the creative has played. The progress event includes an offset attribute that provides a time value (HH:MM:SS or HH:MM:SS.mmm) or percentage (n%) value that indicates the timing for recording a view. The creativeView event can be used to track a view in this case, but details should be negotiated between the publisher and advertiser.

The following example provides a tracking URI for a progress event that is triggered after the Linear creative has played for at least 30 seconds.
```xml
<TrackingEvents>
  <Tracking event="progress" offset=”00:00:30.000”>
    <![CDATA[ http://ad.server.com/view.gif ]]>
  </Tracking>
</TrackingEvents>
```
Video players that support Skippable Linear Ads must send a request to the URI provided for the progress event, if one is provided. If progress offsets are provided in percentage values when duration is unknown, then the video player can ignore the progress event. Multiple progress events with different offset values may be used to track different time points in the Linear creative timeline.

Regardless of the progress event record, publishers and advertisers must negotiate the terms for counting views based on progress events.

**General Implementation Note**
> Video players complying with the Skippable Ad format must support the progress event, but actual counts based on progress values are dependent on terms negotiated between the publisher and advertiser.

The progress event provides metrics comparable to the quartile tracking events (i.e. firstquartile, midpoint, thirdquartile, complete) when progress offsets are set at 25%, 50%, 75% and 100%. However, progress events are tracked separately so quartile events must still be supported when provided.