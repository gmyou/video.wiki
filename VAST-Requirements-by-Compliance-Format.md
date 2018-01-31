# VAST Requirements by Compliance Format
In VAST 3.0, a video player may choose to support different video ad formats while maintaining VAST- compliant status. Video players may opt to support one or more of five VAST ad formats:
* Linear Ads
* Skippable Linear Ads*
* Companion Ads*
* NonLinear Ads
* Ad Pods*

*Skippable Linear Ads and Ad Pods require support for Linear Ads. Companion Ads require support for either Linear Ads or NonLinear Ads.

Providing optional compliance formats enable video players to be compliant with VAST guidelines while only supporting the formats that best suit their video publishing model. Allowing the option of complying with select ad formats helps to increase adoption across the industry, making it easier for video ad servers to increase reach across more publisher platforms.

**Identifying Ad Formats in a VAST Response**
The following table summarizes the properties for elements found in a VAST response that represents one of the five VAST ad formats. A check ✓ under one of the ad format columns indicates that the VAST element in that row should be found in the VAST response.

Engineers can use the following table to program video players that quickly identify the VAST Ad formats included in the VAST response.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.png?raw=true)

> *Companion creative must be served with either Linear or NonLinear creative and cannot be served alone. Also, the `<CompanionAds>` element can be served in a VAST response for any other ad format. As long as the attribute, required=”none”, is present the video player can choose to ignore any companion creative included.

Signature element properties for other formats may be found but can be ignored if they represent an ad format not supported.

For example, if the video player supports only Linear Ads but the VAST response contains `<Ad>` elements with sequence attributes intended to play as an Ad Pod, as long as there’s at least one `<Ad>` element with no sequence attribute, the video player can ignore the additional sequenced `<Ad>` elements. But if the only options for ad formats found in the VAST response are those of a format the video player doesn’t support, then the video player can reject the ad and notify the ad server using the `<Error>` element for the `<Ad>`.

Likewise, if a video player supports multiple formats such as both Linear Ads and Companion Ads (supporting the popular “linear with companion” offering), the signature element properties for both formats should be respected.

Details for each of these compliance categories follow in sections 2.3.1-2.3.5.