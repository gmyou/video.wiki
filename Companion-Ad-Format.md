# Companion Ad Format
Linear ads are often served with Companion ads—ads served outside of the video player on the publisher page. Since these ads are often served with Linear ads placed in front of video content, the format is commonly called “pre-roll with Companion.” In VAST 3.0 and later, VAST-compliant video players may choose whether they want to support this format or not.

Companion ads are not generally served without a Linear or NonLinear Ad and are more commonly served with Linear ads.

The VAST response for a Linear Ad with Companions contains both a `<Linear>` creative and a `<CompanionAds>` creative, as represented in the following example:

```xml
... 
<InLine>
  <Creatives>
    <Creative>
      <Linear>...</Linear>
    </Creative>
    <Creative>
      <CompanionAds>
        <Companion>...</Companion>
      </CompanionAds>
    </Creative>
  </Creatives>
</InLine>
...
```

## Companion Ad Structure
Unlike `<Linear>` and `<NonLinear>` elements, the `<CompanionAds>` element may contain one or more Companion ads, each Companion within its own `<Companion>` element.
The following diagram illustrates the structure of a VAST InLine Ad containing Linear and CompanionAds creative.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.3.1.png?raw=true)

Each `<Companion>` element must specify at least one resource file that may be one of: `<StaticResource>`, `<IFrameResource>` or `<HTMLResource>`. The resource used identifies the format of the creative file and provides a CDATA-wrapped URI to the file.