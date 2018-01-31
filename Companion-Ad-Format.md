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

## Companion Resource Elements
Companion resource types are described below:
* StaticResource: Describes non-html creative where an attribute for creativeType is used to identify the creative resource platform. The video player uses the creativeType information to determine how to display the resource:
  * Image/gif, image/jpeg, image/png: displayed using the HTML tag `<img>` and the resource URI as the src attribute.
  * Application/x-javascript: displayed using the HTML tag `<script>` and the resource URI as the src attribute.
  * application/x-shockwave-flash: displayed using a FlashTM player
* IFrameResource: Describes a resource that is an HTML page that can be displayed within an
Iframe on the publisher’s page.
* HTMLResource: Describes a “snippet” of HTML code to be inserted directly within the publisher’s
HTML page code.

VAST 3.0 allows for multiple resource files in one `<Companion>` element. The video player should poll the resource files in each `<Companion>` element to find the most appropriate file to display.

The following diagram illustrates a `<Companion>` element with two resource files. The video player should display the Companion creative using the most appropriate resource file provided.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.3.2.png?raw=true)

**Video Player Implementation Note**
 
> VAST 3.0 now allows multiple resource elements for one `<Companion>` element. The video player should poll `<Companion>` elements to find the most appropriate creative to display. For example, if the content publisher accepts html resource files, then the video player should look for the <HTMLResource> element among the available resource files in the `<Companion>`.
Previous versions of VAST allowed only one resource file for each `<Companion>` element. This is a significant change and should be noted.

The following VAST example is a sample of a `<Companion>` element with multiple resource files:
```xml
<CompanionAds required=”all”>
 <Companion id=1>
  <StaticResource type=”image/jpg”><![CDATA[http://AdServer.com/companion1.jpg]></StaticResource>
  <HTMLResource><!CDATA[http://AdServer.com/companion1.html]> </HTMLResource>
 </Companion>
 <Companion id=2>
  <StaticResource type=”image/jpg”><![CDATA[http://AdServer.com/companion2.jpg]></StaticResource>
  <HTMLResource><!CDATA[http://AdServer.com/companion2.html]> </HTMLResource>
 </Companion>
</CompanionAds>
```