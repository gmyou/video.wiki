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