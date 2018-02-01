### Wrapper Chain and Multiple Ad Management Using Attributes
As a gateway to additional Wrappers in a chain of VAST responses, the Wrapper is in a position to prevent subsequent Wrappers from being served or to instruct the video player on what to do with the ads in subsequent Wrappers.
For example, a Wrapper may redirect the video player to a network for the Ad. If the target network has no ads to offer, it may redirect to yet another network for the Ad. However, the originating Wrapper may want to limit Ad selection to only the target network.
In another example, a Wrapper may represent an Ad in a Pod of ads and may want to allow only one Ad to fill its place in the Pod. Or in the case of a no-ad response, the Wrapper may provide instruction for how to select from additional ads to fill the empty opportunity placement.
Wrapper chain and multiple Ad management is handled with three attributes for the `<Wrapper>` element in VAST:

* followAdditonalWrappers: a Boolean value that identifies whether subsequent wrappers after a requested VAST response is allowed. If false, any Wrappers received (i.e. not an Inline VAST response) should be ignored. Otherwise, VAST Wrappers received should be accepted.
* allowMultipleAds: a Boolean value that identifies whether multiple ads are allowed in the requested VAST response. If true, both Pods and stand-alone ads are allowed. If false, only the first stand-alone Ad (i.e. no sequence value for the Ad) in the requested VAST response is allowed.
* fallbackOnNoAd: a Boolean value that provides instruction for using an available Ad when the requested VAST response returns no ads. If true, the video player should select from any stand-alone ads available. If false and the Wrapper represents an Ad in a Pod, the video player should move on to the next Ad in a Pod; otherwise, the video player can follow through at its own discretion where no-ad responses are concerned.

**Infinite Loops**
When serving an Ad involves a chain of Wrappers, an infinite loop is possible where a chain of Wrappers never results in a final InLine VAST response. The video player can be programmed to detect these loops and react accordingly.

**Video Player Implementation Note**
> The video player should be aware of infinite Wrapper loops and be prepared to respond either with an `<Error>` or other appropriate action.

### Wrapper Creative
Since a Wrapper redirects the video player to another server for the Ad, including creative in the Wrapper is optional. In some cases, the Companion creative for an Ad may be included with resource files in the Wrapper, while redirecting the video player to another server for the Inline Linear or NonLinear portion of the Ad.

Creative elements in a Wrapper are typically used to collect tracking information on the InLine creative that are served subsequent to the Wrapper. If the `<Creatives>` element is included in the Wrapper, one or more `<Creative>` elements may be included (but is not required; an empty <Creatives> element is acceptable). At most, each `<Creative>` element may contain one of: `<Linear>`, `<NonLinearAds>`, or `<CompanionAds>`.

Wrapper creative differ from InLine creative. The following sections describe each in detail.

### Linear Creative Format within a Wrapper
The most important difference between a Wrapper Linear creative and an Inline one is that a Wrapper Linear creative is absent of any media files. The only elements allowed in a Wrapper Linear creative are `<VideoClicks>` and `<TrackingEvents>`. These tracking elements enable tracking data to be collected at the Wrapper for any events that occur in the Inline Linear creative that is served following the Wrapper.

A Linear creative in a VAST Wrapper is structured as illustrated in the following diagram:

![Linear Creative Format within a Wrapper](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.4.png?raw=true)

**Video Player Implementation Note**
The video player must send requests to each of the tracking URIs provided in the Wrapper elements under `<TrackingEvents>` and `<VideoClicks>` whenever the associated tracking event occurs in the InLine Linear Ad that is served.

Please see section 2.3.1.7 for details about tracking Linear creative.

### NonLinear Creative Format within a Wrapper
The Wrapper `<Creative>` element may contain up to one `<NonLinearAds>` element. One or more optional `<NonLinear>` and `<TrackingEvents>` elements may be included.

**Important Implementation Note**
> NonLinear resource elements are removed from the Wrapper format in VAST 3.0. While NonLinear resource files may have rarely, if ever, been provided in a Wrapper response, this change is significant and should be noted.

Each <NonLinear> Wrapper element may be structured for tracking purposes, used for tracking the Inline NonLinear response served subsequent to the Wrapper. The <NonLinearAds> element for a Wrapper may be structured as illustrated in the following diagram.

![NonLinear Creative Format within a Wrapper](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.5.png?raw=true)

In the Wrapper, the `<NonLinearClickthrough>` element is not included because opening a specified Webpage can only be done in the Inline response. The `<NonLinearClickTracking>` element in the Wrapper is used to track clickthrough activity from the Inline NonLinear creative. See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

Other tracking events relevant to those in the Inline creative can also be included in the Wrapper response and are used to notify the Wrapper Ad server when specific events occurred. See section 2.3.4.5 for details on tracking NonLinear creative.

**Video Player Implementation Note**
> All `<NonLinearAds>` tracking elements in a Wrapper response must be respected. Please review section 2.3.4.5 regarding NonLinear tracking details.

### Companion Creative Format in Wrapper Ads
Unlike Linear and NonLinear creative, Companion creative can be served directly within a VAST Wrapper response but may also be used for tracking purposes. When Companion creative are not included in the Wrapper response, only Companion tracking events (which are optional) need to be provided.

The structure for a Companion in a Wrapper response that is used for tracking purposes is illustrated in the following diagram.

![Companion Creative Format in Wrapper Ads](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.6.png?raw=true)

An Inline Companion clickthrough can be tracked in the Wrapper using the `<CompanionClickTracking>` element. See section 2.2.5.2 for details about when to use the clickthrough and click-tracking elements.

**Ad Server Implementation Note**
> The `<CompanionClickTracking>` element can be used in a Wrapper to track clicks on InLine Companion creative. However, correct association of the Inline clickthrough to the appropriate Wrapper tracking element may not be an exact match when multiple Companions are offered.

When multiple Companion creative are included in the Inline response, identifying which Companion clickthrough event should be associated with the Wrapper tracking element can be difficult. The video player may associate Inline Companion clickthrough activity to Wrapper `<CompanionClickTracking>` events at its own discretion. The Companion id attribute may be a useful association if provided, or the video player can match width and height attributes.

**Video Player Implementation Note**
> The video player must attempt to associate Inline Companion clickthrough activity with appropriate `<CompanionClickTracking>` elements in the Wrapper if provided. Methods for association are at the video player’s discretion.

The structure for a VAST Wrapper response that serves Companion creative directly within the Wrapper is identical to the structure for an Inline VAST response and is illustrated in section 2.3.3.1.

When the video player displays a Companion Ad from creative that was provided directly within the `<Wrapper>` element, the video player should track the Companion Ad the same way it would track an Ad provided in an `<InLine>` element.

### Wrapper Conflict Management and Precedence
When Companion creative are included directly in the Wrapper response, conflict may occur. In a VAST Ad, whether served with multiple Wrappers or in one Inline response, all creative offered is intended to be part of the same creative concept, and the video player should attempt to display all creative presented in the response (or in a chain of responses). However, when conflict occurs, the video player should favor creative offered closest to the Inline response.

For example, if a Wrapper contains Companion creative and the Inline response also contains Companion creative, the Companion creative in the Inline response should be selected (unless both creative can be displayed without conflict).

In another example, if the Inline response is absent of any Companion creative but two or more Wrappers contain Companion creative, then creative for the Wrapper served closest to the Inline response should be favored. However, if multiple creative can be served without conflict, the video player should attempt to display whatever creative it can.