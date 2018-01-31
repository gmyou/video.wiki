# Ad Pods
A pod of ads is a sequence of Linear ads that are played back to back. Commercial breaks on TV are examples of pods. Pods are commonly used in long-form videos to create a TV-like ad experience.

## Ad Pods and Stand-Alone Ads
A pod of ads is described by a single VAST response with multiple `<Ad>` elements, each with a distinct sequence attribute, starting with 1 and numbered sequentially. Only Linear ads can comprise a Pod and all `<Ad>` elements with sequence numbers are part of the Pod. The exception to this requirement is that the last Ad in a Pod may contain a NonLinear creative in addition to the Linear creative. All `<Ad>` elements with no sequence number are not part of the Pod and are considered to be stand-alone ads.

The following diagram represents the structure of a VAST response with three sequential ads considered part of an Ad Pod and one stand-alone Ad. The diagram also illustrates how the last Ad in a Pod may contain a NonLinear creative in addition to the Linear creative.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.5.1.png?raw=true)

A Pod of ads is intended to be played in sequence and in its entirety. In this format, a VAST response can contain only one Ad Pod. Stand-alone ads can be considered part of an “ad buffet” from which a video player can choose as many or as few ads as needed in a given circumstance. Stand-alone ads may be provided as a secondary choice when the Ad Pod cannot play or when a particular Ad in the Pod cannot play. When an Ad Pod follows a Wrapper, attributes can be used to managed which ads should be played and are described in section 2.4.1.2

When the Ad Pod is served as a singular Inline response (without a Wrapper), playing the Pod or selecting one or more stand-alone ads from the buffet is left to the video player’s discretion and may involve instructions passed to the player by mechanisms outside of the scope of VAST. The IAB VMAP guideline includes such an option. See section 3.1 and the IAB VMAP guideline document for more information.