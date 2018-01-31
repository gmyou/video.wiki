# Ad Pods
A pod of ads is a sequence of Linear ads that are played back to back. Commercial breaks on TV are examples of pods. Pods are commonly used in long-form videos to create a TV-like ad experience.

## Ad Pods and Stand-Alone Ads
A pod of ads is described by a single VAST response with multiple `<Ad>` elements, each with a distinct sequence attribute, starting with 1 and numbered sequentially. Only Linear ads can comprise a Pod and all `<Ad>` elements with sequence numbers are part of the Pod. The exception to this requirement is that the last Ad in a Pod may contain a NonLinear creative in addition to the Linear creative. All `<Ad>` elements with no sequence number are not part of the Pod and are considered to be stand-alone ads.

The following diagram represents the structure of a VAST response with three sequential ads considered part of an Ad Pod and one stand-alone Ad. The diagram also illustrates how the last Ad in a Pod may contain a NonLinear creative in addition to the Linear creative.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.5.1.png?raw=true)

A Pod of ads is intended to be played in sequence and in its entirety. In this format, a VAST response can contain only one Ad Pod. Stand-alone ads can be considered part of an “ad buffet” from which a video player can choose as many or as few ads as needed in a given circumstance. Stand-alone ads may be provided as a secondary choice when the Ad Pod cannot play or when a particular Ad in the Pod cannot play. When an Ad Pod follows a Wrapper, attributes can be used to managed which ads should be played and are described in section 2.4.1.2

When the Ad Pod is served as a singular Inline response (without a Wrapper), playing the Pod or selecting one or more stand-alone ads from the buffet is left to the video player’s discretion and may involve instructions passed to the player by mechanisms outside of the scope of VAST. The IAB VMAP guideline includes such an option. See section 3.1 and the IAB VMAP guideline document for more information.

## Playing a Pod of Ads
When electing to play a Pod of ads returned by the ad server, the video player should play the ads in the Pod in the prescribed sequence and should play as many of the ads as possible. The player may elect not to play all of the ads (truncating the Pod from the end) if either: the ads cannot be played because they cannot physically fit into the stream (such as when time is limited in a live stream) or if the entire Pod of ads returned by the ad server violated any limits specified by the calling video player (i.e. number of ads to return, or maximum Pod duration).

When an Ad Pod is the result of following a VAST `<Wrapper>` the same impression and tracking URIs in the VAST `<Wrapper>` are called as each Ad is played in the Pod.

Should an Ad in a Pod fail to play after a “no ad” response from a secondary ad server, the video player should substitute an un-played stand-alone Ad from the response. See section 2.4.2.4 for details on a no ad response.

## Ad Pod Example

In the following VAST example, the first three `<Ad>` elements form the Pod; the last two are stand-alone ads. The video player must choose between displaying the three-ad Pod, or one or more of the standalone ads. Within the VAST response, the three elements of the Pod need not appear in the right order or back to back, but the video player must find and display Pod ads sequentially.
```xml
<VAST>
  <Ad sequence=1>...</Ad>
  <Ad sequence=2>...</Ad> 
  <Ad sequence=3>...</Ad> 
  <Ad>...</Ad>
  <Ad>...</Ad>
</VAST>
```