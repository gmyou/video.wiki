## Industry Icon Support
Several initiatives in the advertising industry involve using an icon that overlays on top of an Ad creative to provide some extended functionality such as to communicate with consumers or otherwise fulfill requirements of a specific initiative. Often this icon and its functionality may be provided by a vendor, and is not necessarily served by the ad server or included in the creative itself.

One example of icon use is for compliance to certain Digital Advertising Alliance (DAA) self-regulatory principles for online behavioral advertising (OBA). This section provides an overview of how video players can support the use of icons in a general manner while using the DAA’s Advertising Option icon, commonly known as the “AdChoices” icon, as a specific example.

### Icon Use Case: AdChoices for Online Behavioral Advertising (OBA)
The DAA sets forth principles that endeavor to give consumers a better understanding of and greater control over ads that are customized based on the consumer’s online behavior. This control is made available to the consumer in the form of the AdChoices icon, which is displayed in a prominent location in or around the Ad creative. When a consumer clicks the icon, they may be offered: information about the ad server and data providers used to select the Ad, options to learn more about OBA, and the ability for consumers to opt out from receiving OBA ads in the future.

### The `<Icons>` Element
VAST 3.0 introduces the `<Icons>` element, which is offered under the `<Linear>` creative element for both Inline and Wrapper ads.

The following diagram illustrates the general process for how the `<Icons>` element is represented in a VAST response.

![The <Icons> Element](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.3.2.png?raw=true)

The Icon Provider Server represented in this diagram may be the same server that serves the VAST response but more commonly, is a vendor that serves the icon from its own systems.

When the `<Icons>` element is included in the VAST response, the video player must display the object as an overlay on top of the Linear Ad with which the icon is served and after the ad video has started (i.e. first frame of video is displayed in the player).

**Video Player Implementation Note**
> Since a vendor often serves icons and may charge advertising parties for each icon served, the video player should not pre-fetch the icon resource until the resource can be displayed. Pre-fetching the icon resource may cause the icon provider to falsely record an icon view when the icon may not have been displayed.