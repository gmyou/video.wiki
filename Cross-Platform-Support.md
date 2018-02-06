## 1.3 Cross-Platform Support

VPAID is designed as a platform-independent API. The API must be defined individually for each platform that the video player and in-line video ad unit run on: AS2, AS3, Silverlight, JavaScript. However, to be clear, it does not help bridge platforms. Nothing in VPAID enables an executable ad unit designed to run on one platform such as FlashTM, run in a video player that does not support that platform (i.e. built using JavaScript).

## 1.4 Scope and Limitation

VPAID is designed for video players that are capable of loading and running executable in- stream video ad units using one of the supported platforms. The scope of this guideline is to provide recommendations that enable a common interface between an in-stream video ad unit and video player so that the video player can execute on an ad unit’s interactive instructions and record/report the results. Other uses are possible, but certain limitations and specific scope should be noted.

**Note**: VPAID is not limited to an interface specifically between an ad unit and a video player. Other application interface layers may work with VPAID as long as, when combined, the VPAID specification and interface are respected.

The following technical scenarios are out of scope:

**Bridging Video Player and Ad Unit Technologies**: While VPAID establishes a common interface to bridge communication between an ad unit and the video player, the technology supports ad unit display behavior and tracking capabilities. Specifications for playing an ad unit of one technology within the video player of another technology are not included. For example, VPAID doesn’t enable a FlashTM player to play SilverlightTM ads. Mechanisms exist for addressing the incompatibility, but are not covered as a feature of VPAID at this time.

**Preloading Logic**: VPAID enables the video player to preload an ad unit before rendering it. However, these guidelines don’t address the logic for how to preload an ad or how to deal with the ramifications that preloading has on impression counts.

**Impression and Display Tracking Guidelines**: VPAID enables rich display and interaction tracking and provides details about how this works. However, the timing and method for what and when to count is out of scope for this document. Please refer to the IAB Digital Video Ad Measurement Guidelines for impression and display tracking guidelines.

**Ad Rule Management**: The logic for managing ad rules and any included business rules for deciding when to make an ad call and which type of ad to call are out of scope for this document.

## 1.5 VPAID, MRAID and Mobile Technology

VPAID was designed to work across multiple platforms, many of which include various mobile devices. However, VPAID interactions are limited where specific mobile interactions apply. For example, VPAID isn’t designed to track use of the accelerometer in mobile devices such as when the user “shakes” the mobile device to play a song or initiate some other action.

IAB offers a specification for managing interactions between mobile apps and rich media ad units. The Mobile Rich Media Ad Interface Definition (MRAID) can be used for ads targeted specifically to mobile devices where ads are played in mobile applications, but VPAID is for use in campaigns targeted to digital video across any technical video player platform, including mobile.