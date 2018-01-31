## Other Companion Elements
The following elements are optional under the <Companion> element:
* AltText: used to provide an image description that displays when a user mouses over the Companion creative
* CompanionClickThrough: provides a URL to an advertiser-related page when the user clicks the ad; only necessary for static resource files that lack technology to provide a clickthrough
* CompanionClickTracking: used to track Companion clickthroughs
* TrackingEvents: a container for the <Tracking> element used to track defined metrics defined by
the event attribute
* AdParameters: used to pass information to the creative unit; includes the attribute xmlEncoded
that is a Boolean value for identifying whether the <AdParameters> value is xml encoded.

## The “required” Attribute for CompanionAds
In VAST 3.0, the required attribute for the `<CompanionAds>` element provides information about which Companion creative to display when multiple Companions are supplied and whether the Ad can be displayed without its Companion creative. The value for required can be one of three values: all, any, or none.
The expected behavior for displaying Companion ads depends on the following values:

* all: the video player must attempt to display the contents for all `<Companion>` elements provided; if all Companion creative cannot be displayed, the Ad should be disregarded and the ad server should be notified using the `<Error>` element
* any: the video player must attempt to display content from at least one of the `<Companion>` elements provided (i.e. display the one with dimensions that best fit the page); if none of the Companion creative can be displayed, the Ad should be disregarded and the ad server should be notified using the `<Error>` element
* none: the video player may choose to not display any of the Companion creative, but is not restricted from doing so; the ad server may use this option when the advertiser prefers that the master ad be displayed with or without the Companion creative

If not provided, the video player can choose to display content from any or none of the `<Companion>` elements. In all cases when Companions are displayed, the video player should display Companion creative at the same time as the Linear or NonLinear master creative.

## Companion Attributes
The following attributes are available for the `<Companion>` element. Required attributes:

* width: (required) the pixel width of the placement slot for which the creative is intended
* height: (required) the pixel height of the placement slot for which the creative is intended

Each `<Companion>` element must specify the intended display placement dimensions in pixels using the width and height attributes. These dimensions should reflect the dimensions of the placement on the page that is targeted, so that the video player can use them to match the Companion to the right ad spot on the page.

The optional assetWidth and assetHeight attributes described below may be used to provide pixel dimensions for the creative asset. The dimensions of the actual resource may differ slightly from intended placement dimension although variations are discouraged.

Optional attributes:

* id: an optional identifier for the creative
* assetWidth: the pixel width of the creative
* assetHeight: the pixel height of the creative
* expandedWidth: the maximum pixel width of the creative in its expanded state
* expandedHeight: the maximum pixel height of the creative in its expanded state
* apiFramework: the API necessary to communicate with the creative if available
* adSlotID: used to identify desired placement on a publisher’s page; values to be used should be
discussed between publishers and advertisers
* required: a value of either “all,” “any,” or “none” identifying whether (and how many) of the
companion creative should be displayed with the ad (see section 2.3.3.4 for details)

## The Optional adSlotID Attribute for `<Companion>`
Advertisers and publishers can use the adSlotID attribute to match Companion creative to appropriate placement areas reserved on the Publishers page. Values for this attribute have yet to be determined, as long as the value returned by the ad server matches one offered by the video player and the dimensions are compatible, the video player should respect the ad server’s suggestion.

## Tracking Details
A `<Companion>` element many contain the `<TrackingEvents>`, `<CompanionClickThrough>` or `<CompanionClickTracking>` or '<CompanionClickTracking>' elements, as represented int the following diagram.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.3.7.png?raw=true)

The `<TrackingEvents>` element may contain one or more `<Tracking>` elements, but the only event available for tracking under each Companion is the `creativeView` event. The `creativeView` event tracks whether the Companion creative was viewed. This view does not count as an impression because impressions are only counted for the Ad and the Companion is only one part of the Ad.

The `<CompanionClickThrough>` element is provided to enable a clickthrough for any static resources that cannot provide clickthroughs of their own.

The `<CompanionClickTracking>` element is used to track clicks in the companion creative when the creative handles the clickthrough using an interactive API such as VPAID.

See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

As with all tracking events that are implemented, the video player must send a request to the tracking URI provided. When multiple `creativeView` tracking events are provided, the video player must send requests for each of the events provided simultaneously or as close in time as possible. Any delay in sending requests for all `creativeView` tracking events may result in count discrepancies for the participating ad servers.

**Ad Server Implementation Note**
 
> A `<CompanionClickThrough>` element is provided to enable a clickthrough for Companion creative that is a `<StaticResource>`. Creative resources that are provided under `<IFrameResource>` and `<HTMLResource>` can provide their own clickthrough.