# Ad Pods
A pod of ads is a sequence of Linear ads that are played back to back. Commercial breaks on TV are examples of pods. Pods are commonly used in long-form videos to create a TV-like ad experience.

## Ad Pods and Stand-Alone Ads
A pod of ads is described by a single VAST response with multiple `<Ad>` elements, each with a distinct sequence attribute, starting with 1 and numbered sequentially. Only Linear ads can comprise a Pod and all `<Ad>` elements with sequence numbers are part of the Pod. The exception to this requirement is that the last Ad in a Pod may contain a NonLinear creative in addition to the Linear creative. All `<Ad>` elements with no sequence number are not part of the Pod and are considered to be stand-alone ads.

The following diagram represents the structure of a VAST response with three sequential ads considered part of an Ad Pod and one stand-alone Ad. The diagram also illustrates how the last Ad in a Pod may contain a NonLinear creative in addition to the Linear creative.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.5.1.png?raw=true)