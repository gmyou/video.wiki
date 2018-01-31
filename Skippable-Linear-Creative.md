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