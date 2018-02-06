# 5 Example Ads and the VPAID Process

To show how VPAID works in different video ad types, we’ve represented the VPAID process for four common ad types:

* Clickable Pre-Roll
* Companion Banner (achieved without VPAID) 
* Overlay Banner
* Overlay Banner with Click-to-Linear Video Ad

## 5.1 Clickable Pre-Roll
Clickable pre-roll ads are used to enable an interactive overlay for a video ad served in advance of video content. In a clickable pre-roll ad, the viewer can interact with the overlay image or text and ultimately be redirected to the advertiser’s specified webpage.

![](https://github.com/gmyou/video/blob/master/asset/vpaid/5.1.png?raw=true)

**VPAID Process for a Clickable Pre-Roll Ad:**

1. Video player calls handshakeVersion("2.0").
  * Ad unit returns "2.0"
2. Video player calls initAd(500, 400, "normal", 500).
  * Ad unit loads and return `AdLoaded`.
3. Video player calls `startAd()`
  * Ad unit starts ad display and returns `AdStarted`.
4. Video player gets `adLinear`
  * Video player sees that the value is `true`.
  * Video player delays loading/displaying content video.
5. Video player gets `adDuration`, sets `adVolume`, manages playback with calls to `pauseAd()`, `resumeAd()`, etc. *
  * Ad unit responds appropriately to each call.
  * When ad play is complete, ad unit sends `AdStopped`.
6. Video player buffers and plays content video.

*Without VPAID, the interactivity offered in step 5 is only possible with a custom solution. The `adDuration` property in VPAID supports variable duration resulting from interaction. The `resizeAd()` method ensures predictable ad size scaling. And the set `adVolume` property enables control over ad volume.

## 5.2 Companion Banner

The companion ad format is used with linear ads to provide an interactive ad outside the video player (shown below the video player in the example).

![](https://github.com/gmyou/video/blob/master/asset/vpaid/5.2.png?raw=true)

The companion banner information can be provided either in the initial VAST response, or by using the VPAID `adCompanions()` property. See section 3.2.9 for more information.

## 5.3 Overlay Banner
An overlay banner is an ad that displays over content video during video playback. The video player may control the designated ad display area dimensions, position and display timing.

![](https://github.com/gmyou/video/blob/master/asset/vpaid/5.3.png?raw=true)

**VPAID Process for Overlay Banners:**

1. Video player calls handshakeVersion("2.0").
  * Ad unit returns "2.0"
2. Video player calls initAd(500, 400, "normal", 500).
  * Ad unit loads and return `AdLoaded`.
3. Video player calls `startAd()`
  * Ad unit starts ad display and returns `AdStarted`.
4. Video player gets `adLinear`
  * Video player sees that the value is `false`.
  * Video player delays loading/displaying content video.
  * Video player may begin playing content video when ready.
5. Video player calls `stopAd()` when ad display time has elapsed.
  * Ad unit stops ad play, cleans up resources and responds with `AdStopped`.
6. Content video continues to play.

Without VPAID, the overlay banner can be executed using a non-linear ad with defined duration in which the video player defines ad position. However, interaction is limited unless VPAID or some custom solution for the ad unit and video player is implemented. The example below shows how VPAID enables interactivity for the overlay banner.

## 5.4 Overlay Banner with Click-to-Linear Video Ad
VPAID enables a rich, interactive experience in video overlay banners. As in the standard overlay example on the previous page, the ad displays over the content video while the content video is playing. However, VPAID enables the video player to stop its video content playback when a viewer clicks the ad so that the ad unit can initiate a linear video ad or expand for a broader engagement opportunity. When the linear ad or expanded portion has completed, the content video resumes playback.

![](https://github.com/gmyou/video/blob/master/asset/vpaid/5.4.png?raw=true)

VPAID Process for a Click-to-Linear Video Ad:
1. Video player calls handshakeVersion(“2.0”). 
  * Ad unit returns ”2.0.”
2. Video player calls initAd(500, 400, “normal”, 500). 
  * Ad unit loads and returns AdLoaded.
3. Video player calls startAd().
  * Ad unit starts ad display and returns AdStarted.
4. Video player gets adLinear.
  * Video player sees that the value is false. 
  *Video player delays loading content video.
5. If viewer clicks to expand the ad:
  * Ad unit sets `adLinear` = true and sends `AdLinearChange`.
  * Ad may set `adExpanded` = true and send `AdExpandedChange`
  * Ad sends `AdInteraction`.
  * Video player pauses content video.
  * The video ad plays and completes.
  * Ad unit sets `adExpanded` = false and sends `AdExpandedChange`.
  * Ad unit sets `adLinear` = false and sends `AdLinearChange`.
  * Video player continues content video playback
6. Video player calls `stopAd()` when ad display time has elapsed
  * Ad unit sends `AdStopped`.
  * Video player continues content video playback.

Without VPAID (or a custom solution), this interaction is not possible. Other interactions, such expanding the ad upon click and variable duration dependent on interaction, are also