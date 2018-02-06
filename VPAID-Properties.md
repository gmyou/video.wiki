## 3.2 Properties

The video player can access all properties on the ad unit’s VPAID member property object. If the property is a get property, the ad unit writes to the property and the video player reads from the property. If the property is set property, the video player writes to the property and the ad unit reads from the property.

### 3.2.1 adLinear
get adLinear : Boolean

The adLinear Boolean indicates whether the ad unit is in a linear (true) or non-linear (false) mode of operation. The adLinear property should only be accessed after the ad unit has dispatched the AdLoaded event or after an AdLinearChange event.

The adLinear property affects the state of video content. When set to true, the video player pauses video content. If set to true initially and the ad unit is designated as a pre-roll (defined externally), the video player may choose to delay loading video content until ad playback is nearly complete.

### 3.2.2 adWidth
get adWidth : Number

The adWidth property is new to VPAID 2.0.

The adWidth property provides the ad’s width in pixels and is updated along with the adHeight property anytime the AdSizeChange event is sent to the video player, usually after the video player calls resizeAd(). The ad unit may change its size to width and height values equal to or less than the values provided by the video player in the Width and Height parameters of the resizeAd() method. If the ViewMode parameter in the resizeAd() call is set to “fullscreen,” then the ad unit can ignore the Width and Height values of the video player and resize to any dimension. The video player may use adWidth and adHeight values to verify that the ad is appropriately sized.

**Note**:adWidth **value may be different than** resizeAd() **values**
The value for the adWidth property may be different from the width value that the video player supplies when it calls resizeAd(). The resizeAd() method provides the video player’s maximum allowed value for width, but the adWidth property provides the ad’s actual width, which must be equal to or less than the video player’s supplied width.

### 3.2.3 adHeight
get adHeight : Number

The adHeight property is new to VPAID 2.0.

The adHeight property provides the ad’s height in pixels and is updated along with the adWidth property anytime the AdSizeChange event is sent to the video player, usually after the video player calls resizeAd(). The ad unit may change its size to width and height values equal to or less than the values provided by the video player in the Width and Height parameters of the resizeAd() method. If the ViewMode parameter in the resizeAd() call is set to “fullscreen,” then the ad unit can ignore the Width and Height values of the video player and resize to any dimension. The video player may use adWidth and adHeight values to verify that the ad is appropriately sized.

**Note**: adHeight **values may be different than** resizeAd() **values**
The value for the adHeight property may be different from the height value that the video player supplies when it calls resizeAd(). The resizeAd() method provides the video player’s maximum allowed value for height, but the adHeight property provides the ad’s actual height, which must be equal to or less than the video player’s supplied height.