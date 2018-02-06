# 3 VPAID Protocol Details

VPAID protocols enable the video player and the ad unit to communicate the state of the ad playback and include methods, properties and events.

The diagram below provides an example of how methods and events are used in sequence by the ad unit and video player. The video player on the left of the diagrams makes calls (red) to the ad unit on the right. The ad unit responds by dispatching events (teal) to the video player. Sometimes, the video player checks (or “gets”) ad unit properties (yellow) and uses the information to modify its UI or manage content video playback.

![](https://github.com/gmyou/video/blob/master/asset/vpaid/3.png?raw=true)

Whenever the video player must wait for the ad unit to respond, the ad unit may take too long to send the appropriate event. In each of these cases, the video player should implement timeout instructions for how to respond in the absence of an expected ad unit response. Please see 0 Error Handling and Timeouts for more information on timeouts.

The following sections provide descriptions for all VPAID protocols.