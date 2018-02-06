# 2. API Reference

This section provides general information about VPAID such as the guiding principles for design, video player and ad unit requirements, dependency on XML, and using VPAID in a VAST context.

## 2.1 Guiding Principles

VPAID was designed using the following guiding principles:

1. Generalized: the API needs to be generalized enough to support emerging interactive ad formats. For example, the API should enable video players to position ads in time and space when sufficient data is available.

2. Simple: the API needs to be as simple as possible while still satisfying the ability to offer generalized support for emerging ad formats (as stated in principle 1 above).

3. Shift the API burden on to the video player: The video player must implement the API so that it can display any VPAID ads without requiring API implementation in simple ad formats.

4. Video Player in control: the API is designed in a way that the ad unit could request certain services from the video player, but the video player ultimately remains in control of the overall run-time environment. For example, the video player has the ability to unload a misbehaving ad unit.

5. Keep the ad unit portable: API specifications should allow the ad unit to be independent of the ad request parameters, XML schema used to traffic the ad unit, reporting beacon formats, etc. Separating the ad unit from specific technologies enables the ad unit to be portable across the multiple ad platforms.

6. Consistency across technology implementations: the API should function across all ad development solutions such as: AS2, AS3, Silverlight, JavaScript, etc.

7. Compatibility with previous versions: In VPAID 2.0 changes and additions were added with respect to compatibility with previous versions of VPAID. A VPAID 2.0 video player should operate without error when interfacing with an ad unit that implements an earlier version of VPAID such as VPAID 1.1. Likewise, a VPAID 2.0 ad unit should display properly in a VPAID 1.1 video player; however, version 2.0 functionality would not be supported. Also, both the ad unit and the video player may need to relax version control in older versions for backwards compatibility. Please report compatibility issues to adtechnology@iab.net, noting the versions of both ad and player tested.

## 2.2 Notation

The following table describes notation conventions used in VPAID.

| name : Type | Specifies a variable, property or method name followed by data types or return data type. |
| -- | -- |
| {} | Specifies an object with name : Type properties |
| Array<Type> | Specifies an array of a particular data type. |
| [] | Specifies optional parameters or data structure properties. |
| &#166; | Specifies “or” for data structure properties. |
| * | Specifies repeat 0 or more times |
| + | Specifies repeat 1 or more times |

## 2.3 Video Player Requirements

The video player must implement ad loading, check for presence of VPAID, and if present, implement the correct VPAID version. Recovery mechanisms should also be in place should the ad unit fail to follow specified protocols correctly. For example, if the video player does not receive the AdStopped event from an ad unit after sending a call to stopAd(), the video player should be prepared to react appropriately.

Without recovery mechanisms, an improperly scripted ad unit may cause the video player to crash. Uncaught exceptions should never be thrown while handling VPAID events from the ad unit. See Implementation sections for more specific requirements. Section 3.4 provides details on error handling and recommended recovery action for specific timeout situations.

### 2.3.1 Displaying the Ad Unit Creative

The video advertising industry expects that an impression has indicated that an ad was viewed by an end user. Therefore, the video player should ensure that no other visual elements from the video player, the webpage, or other ads, display over a video ad that is currently in progress.

Also, since video ad creative are expected to adhere to industry guidelines that include a “Close X” button, the video player should not include its own close button for VPAID ad units.

## 2.4 Ad Unit Requirements

If the ad unit implements VPAID, it must indicate the correct version. The ad unit must implement all methods and properties listed, but can either decline from responding or return a value that indicates that the method or property is not supported. For example, if the ad unit implements VPAID 2.0, then values for properties such as adCompanions or adDuration should be provided but can provide values that indicate that the property is not in use.

The ad unit should never allow uncaught exceptions to be thrown during calls into VPAID from the video player. See Implementation sections for more specific requirements.