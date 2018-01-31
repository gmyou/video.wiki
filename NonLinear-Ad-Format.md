# NonLinear Ad Format
Unlike the Linear Ad, the NonLinear Ad (also called an “overlay”) does not interrupt the video content; it is displayed while the video content is playing, usually along the bottom of the video content display area. One or more `<NonLinear>` ads maybe included within a `<NonLinearAds>` element. The structure of a NonLinear Ad is illustrated in the following diagram:

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.4.png?raw=true)

## NonLinear Resource Elements
Each `<NonLinear>` element may have one or more resource elements that may be one of: `<StaticResource>`, `<IFrameResource>` or `<HTMLResource>`. Each resource element provides a CDATA-wrapped URI to the creative file to be displayed and describes the type of media used to deliver it. These resource types are described below:
