# 1. Introduction

Ads served into a publisher’s video content stream render within the video player environment inline with the video content, while traditional banners render on the webpage itself. The video player makes the ad call (instead of the browser) and interprets the ad response from the ad server. The video player is also the run-time environment for the in-stream video ad unit and controls its lifecycle.

This relationship between the video player and the in-stream video ad unit becomes more complex as technology advances. Many ads displayed in-stream with video content are executable: they contain logic which must be executed by the video player in order to provide an interactive user experience and/or to support the collection of a rich set of interaction metrics. If video players are to support these executable ad units, they require an API to support ongoing communication between the players and the ad units.

VPAID offers an API to facilitate increasing complexity in video advertising, enabling video players to accept more ads, and a platform that offers more value to advertisers and publishers alike.

## 1.1 VPAID Enables Ad Interactivity

Relative to standard linear video ads, executable ads provide a far more dynamic advertising experience for consumers, because they enable rich user interaction. For example, an executable in-stream video ad unit may include additional clickable links and buttons that allow the user to view a longer form of the ad, share the ad using social media, or request more information, such as store locations or show times. These rich interactions can be captured in real-time metrics, offering advertisers interaction reports that are just as rich as the advertising experience. The VPAID API allows advertisers to distribute these executable ads across a broad set of compliant video players and publishers, to many compliant publishers.

In the diagram below, both a VPAID ad unit and a VAST ad unit have been served to a video player:

![](https://github.com/gmyou/video/blob/master/asset/vpaid/1.1.png?raw=true)

The VAST ad unit is served as a package: everything needed to serve the ad is included in the VAST XML document for the ad unit. The video player can only report on certain essential events like start, click, pause, play, etc. User interactions can’t change the ad playback in any way. The ad plays for a set duration with only basic interactions.

With a VPAID-compliant executable ad unit, the interactive experience engages users and offers a dynamic brand opportunity for the advertiser. Such interactions happen in real time and can be reported to the advertiser.

Because VPAID offers such a dynamic advertising experience and a growing acceptance in the industry, advertisers are increasing their use of VPAID-enabled ad units. Publishers offering video players that are VPAID-enabled can accept more of these ads—often for premium compensation.

## 1.2 Video Ad Flow with VPAID


VPAID opens a line of communication between an executable ad unit and a video player. This open line of communication makes it possible for the two to interact. For example, if an ad is designed to play at a particular moment during a video, the video player can notify the ad unit when the moment is reached so the ad can display as designed. Likewise, if the state of an ad changes because of user interaction, notice of the change from the video player can trigger the ad unit to react.

The diagram below displays a simplified example of how a video ad unit and video player interact using VPAID:

![](https://github.com/gmyou/video/blob/master/asset/vpaid/1.2.png?raw=true)


1. **Call**: The player makes an ad call to the ad server. The format for this ad call is not specified in these guidelines in order to maintain flexibility for the many variations of ad server formats.
2. **Response**: The ad server responds with a VAST XML containing a VPAID-compliant executable ad unit.
3. **Ongoing Communication**: The video player and the ad unit remain in communication as the ad executes and displays to the user. Using VPAID, the video player can get and set properties for the ad unit, and the ad unit can dispatch events
to the video player.
4. **Tracking Impressions & Activities**: The video player and the ad unit can each
send impression and activity tracking requests to their respective ad servers (ad server tracking is not specified by VPAID).