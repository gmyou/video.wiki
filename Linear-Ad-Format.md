# Linear Ad Format
The most common type of video advertisement trafficked in the industry is a “linear ad”, which is an ad that displays in the same area as the content but not at the same time as the content. In fact, the video player must interrupt the content before displaying a linear ad. Linear ads are often displayed right before the video content plays. This ad position is called a “pre-roll” position. For this reason, a linear ad is often called a “pre-roll.”

The VAST response structure that represents a Linear Ad is represented in the diagram below.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.1.png?raw=true)

## Linear Elements
A `<Linear>` element has two required child elements, the `<Duration>` and the `<MediaFiles>` element. Additionally four optional child elements are offered: `<VideoClicks>`, `<AdParameters>`, `<TrackingEvents>`, and `<Icons>`.

The following diagram represents the elements that fall directly under the <Linear> element. Elements outlined in red are required.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.1.1.png?raw=true)

## The `<Duration>` Element
The ad duration of a Linear creative is expressed in the `<Duration>` element. Duration is expressed in the “HH:MM:SS.mmm” format (.mmm represents milliseconds and is optional). For example, a 30 second video is represented as follows:
```xml
<Duration>00:00:30</Duration>
```
Or alternately:
```xml
<Duration>00:00:30.000</Duration>
```