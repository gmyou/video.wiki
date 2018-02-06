# 8 JavaScript Implementation

This section outlines JavaScript-based VPAID APIs that can be used by video player and in- stream video ads to interact in a standard way, enabling interoperability between various video player and ad unit implementations for HTML5 capable devices. The Javascript APIs follow the same basic video player and ad unit interaction approach as of FlashTM and SilverlightTM APIs. For example:

1. The video player is responsible for making the ad call and parsing of the ad xml response from the ad server
2. The video player invokes a set of functions provided by the ad VPAID object
3. The ad unit fires events/callbacks for the major events in the ad unit and the video player acts on them
4. The video player provides the ad unit with the location where it is supposed to render itself in

All effort is made to keep the APIs, property, and event definitions consistent with the flash and Silverlight specification, but there are few differences as mandated by the JavaScript language and environment. These differences are described in the following section.

## 8.1 API Specifics
### 8.1.1 Methods

**initAd()**

initAd(width : Number, height : Number, viewMode : String, desiredBitrate : Number, creativeData : Object, environmentVars : Object) : void
* The basic use of initAd() and parameter is same as the AS3 and silverlight implementation, but there are few differences:
  * The 'creativeData' and 'environmentVars' arguments are Objects
  * creativeData parameter is used for passing in additional ad initialization data,
specifically adParameters node of a VAST response.
  * The 'environmentVars' object contains a reference, 'slot', to the HTML element
on the page in which the ad is to be rendered. The ad unit essentially gets control of that element. See the following code example on how to set this value.
  * The 'environmentVars' object would contain a reference, 'videoSlot', to the video element on the page where the ad video is to be rendered and a boolean flag, ‘videoSlotCanAutoPlay’ indicating whether the ‘videoSlot’ is capable of autoplaying. It is upto the player implementation to decide what video element to pass to the ad. Two choices with associated tradeoffs are:
    * The player can pass the video element used for playing the content video.
      * This allows the ad unit and content videos to share the same video element, allowing a consistent user experience between content and ad playback including sharing of the control bar.
      * This approach is similar to flash implementation.
      * This also allows the ad implementer to get around the autoplay limitation in iOS and Chrome mobile where video elements can't start without user interaction
      * In this case, boolean flag , ‘videoSlotCanAutoPlay’, should be set to true.
    * The player can pass a video element different than what it used to play the
content video.
      * The advantage of this choice is that player can pre-buffer the video content to be played after the ad, potentially providing a better content play experience.
      * In this case, on iOS and Chrome mobile, the ad video will not autoplay. For these devices, and any future devices with similar restriction, boolean flag , ‘videoSlotCanAutoPlay’, should be set to false.
      * For the cases where ad video cannot autoplay, it is recommended that the ad video be rendered with “poster” attribute and/or the ad video is built such that the first frame is meaningful to the user.

Example code for populating `CreativeData` and `EnvironmentVars`:

```javascript
// Populating CreativeData - The AdParameters string should be extracted by parsing the VAST XML
CreativeData.AdParameters = “Linear/NonLinear AdParameter node from VAST without the CDATA wrapper”;

// Example assumes that ad is to be rendered within a div with id 'videoAdLayer'
// Example assumes that the content video plays within video element with id ‘videoElement’
var slot = document.getElementById('videoAdLayer'); 

// Share the content video slot with the ad 
environmentVars.slot = slot;
environmentVars.videoSlot = document.getElementById('videoElement');
environmentVars.videoSlotCanAutoPlay = true;
ad.initAd(slot.style.width, slot.style.height, viewMode, desiredBitrate, creativeData, environmentVars)
```

// The following method call is specific to JavaScript

**subscribe**

subscribe (fn : Reference, event : String, [listenerScope : Reference]) :void
* The video player calls this method to register a listener to a particular event
  * fn is a reference to the function that needs to be called when the specified event occurs
  * event is the name of the event that the video player is subscribing to
  * [optional] listenerScope is a reference to the object in which the function is defined

**unsubscribe**

unsubscribe (fn: Reference, event : String) :void
* The video player calls this method to remove a listener for a particular event
  * event is the name of the event that the video player is unsubscribing from
  * fn is the event listener that is being removed

### 8.1.2 Properties
The ad maintains properties described as part of the section 3.2. For the JavaScript implementation, the ad provides a getter, and if the property is settable, a setter function for each of the proprties. Player uses property specific getter and setter functions to access the ad properties. For example, player gets/sets adVolume using the following functions implemented by the ad:

* getAdVolume() : Number
* setAdVolume( val : Number ) : void

If the property can only be read by the player but cannot be set by it, ad only provides a getter function. For example for adExpanded property, ad only provides following getter function:

* getAdExpanded() : Number
Same scheme is used for all of the other properties described in section 3.2.

### 8.1.3 Security
VPAID uses the ad rendering approach as described in the “IAB Best Practice for Rich Media Ads in Asynchronous Ad Documents” found at the following link for further review:

http://www.iab.net/media/file/rich_media_ajax_best_practices.pdf

The VPAID ad unit is rendered within a friendly IFRAME (FIF) and can access the DOM of the page in which the player is rendered.

As modern technology further enables isolation between the display ad and the publisher page content, IAB will embark on developing specifications for enhanced security and VPAID will be updated to incorporate applicable security recommendations.

### 8.1.4 Ad Rendering and Namespace Management

To provide interoperability between the video player and ad unit implementations, the video player and the ad unit must follow, beyond the API specification, guidelines related to ad loading and rendering. The ad loading and rendering guidelines are described below and include example code.

* In order to avoid namespace collisions across multiple ads on the same page, all ad javascript should be loaded in a friendly iframe, effectively making the ad javascript the only element in the new DOM
* A standardized global factory function named 'getVPAIDAd()' will be called in the iframe to get an object of the ad and returned to the video player on the content page.
* Any supporting javascript required by the ad unit would need to be loaded by the ad in the friendly iframe.
* This is the same approach as recommended by the IAB Best Practice for Rich Media Ads in Asynchronous Ad Documents.