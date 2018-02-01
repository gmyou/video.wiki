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
