### Attributes for the `<Icon>` Element
The `<Icons>` element was designed to support multiple industry initiatives that involve icons. The most prevalent initiative at the release of VAST 3.0 was the AdChoices program in the US. However, other programs exist and future programs may develop.

To support multiple icon programs, the `<Icons>` element may include multiple <Icon> elements. Each <Icon> element includes attributes to tell the video player how to display the icon when multiple icons are included as well as what to do when multiple icons of the same program are served with an Ad (as when a chain of wrapper ads each include their own icons). Details about handling precedence and icon collisions can be read in section 2.4.3.6. Required attributes indicate program, size and display location. Addition optional attributes enable other details for the video player.

The following <Icon> element attributes are required:

* **program**: Identifies the industry initiative that the icon supports. When icon elements of multiple programs are served in a chain of Wrapper ads, the video player uses this information to display only one icon from each program.
* **height**: The height (in pixels) of the icon to be overlaid on the Ad.
* **width**: The width (in pixels) of the icon to be overlaid on the Ad.
* **xPosition**: The horizontal alignment location (in pixels) that the video player uses to place the top-left
corner of the icon relative to the ad display area (not necessarily the video player display area). Accepted values are “left,” “right,” or a numeric value (in pixels). A value of “0” (zero) is the leftmost point of the ad display area.
* **yPosition**: The vertical alignment location (in pixels) that the video player uses to place the top-left corner of the icon relative to the ad display area (not necessarily the video player display area). Accepted values are “top,” “bottom,” or a numeric value (in pixels). A value of “0” (zero) is the topmost point of the ad display area.

The xPosition and yPosition attributes are used to position the icon relative to the display area of the Ad (not necessarily the overall video player display area). If the video player is resized, these values should be used to reposition the icon relative to the new display area of the Ad.

The following `<Icon>` element attributes are optional:

* **apiFramework**: The API needed to execute the Icon creative, if applicable.
* **offset**: Start time (in HH:MM:SS or HH:MM:SS.mmm format) for when the video player should display
the icon. The time indicated is offset from when the icon’s associated <Linear> creative is first
displayed to users.
* **duration**: The amount of time (in HH:MM:SS or HH:MM:SS.mmm format), for which the video player
should display the icon. If not present, the video player should display the icon while the ad is displayed or until the user interacts with the ad or the icon.

**Video Player Implementation Note**
> The video player should display the icon element for as long as the ad is displayed or until the user interacts with ad or the icon. If the duration attribute is included, then the icon should be displayed for the duration indicated.

### Structure of the `<Icons>` Element
The `<Icons>` element is a container for one or more `<Icon>` elements. Each `<Icon>` element must contain a resource element that is one of: `<StaticResource>`, `<IFrameResource>`, or `<HTMLResource>`. The resource element must contain a CDATA element that includes the URI to the icon resource file. Optional tracking elements are also provided so that the icon provider can track views and clicks.

The following diagram illustrates the structure of the `<Icon>` element. Dashed connector lines represent optional elements.

![Structure of the <Icons> Element](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.3.4.png?raw=true)

### Icon Clicks and Tracking
One common goal of programs that use video ad icons is to provide consumers with information. This information can be built into the resource file implemented for the icon, or an additional URI can be provided that opens a page when the user clicks the icon. The `<Icon>` element includes an optional `<IconClicks>` element used to load an informational page in a new window as well as track when users clicked the ad.

The `<IconClicks>` element is optional, but if provided must include one `<IconClickThrough>` element that contains a CDATA-wrapped URI to the information page. The video player must load this page in a new window when the user clicks the icon. If the Icon resource is a scripted file, such as FlashTM, the resource file may handle the clickthrough details and may not need to use the `<IconClicks>` element.

Optionally, the <IconClicks> element may also include one or more <IconClickTracking> elements used for tracking clicks, each with its own CDATA-wrapped URI to a tracking resource. When the user clicks the icon, the video player simultaneously loads the `<IconClickThrough>` URI in a new window and the tracking resources for any `<IconClickTracking>` elements. The following example shows a simplified section of a VAST response where the `<Icon>` element uses the `<IconClicks>` element.
```xml
<Icon>
  ...
  <IconClicks>
    <IconClickThrough>
      <![CDATA[http://iconprovider.com/info]>
    </IconClickThrough>
    <IconClickTracking>
      <![CDATA[http://iconprovider.com/click.gif]>
    </IconClickTracking>
  </IconClicks>
</Icon>
```