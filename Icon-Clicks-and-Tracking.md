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

To track icon views (similar to tracking impressions for ads), the `<Icon>` element provides an optional `<IconViewTracking>` element. This element should contain a CDATA-wrapped URI to a tracking resource that the video player must load only after the icon is visible to the user. If a time offset value is indicated using the offset attribute in the `<Icon>` element, the video player must withhold loading the tracking resource until the time indicated.

The following example focuses on the `<IconViewTracking>` element in a VAST response where the `<Icon>` element includes the offset attribute:
```xml
<Icon [required attributes] offset=”00:00:05”>
  ...
  <IconViewTracking>
    <![CDATA[http://iconprovider.com/view.gif]>
  </IconViewTracking>
</Icon>
```

The tracking resource for the `<IconViewTracking>` element in the example above should not be loaded until 5 seconds after the creative served with the icon is visible to the user.

### Precedence and Conflict Management:
As an Ad goes through a delivery chain, companies may include their own Icon element in their wrapper responses. Sometimes these multiple icon elements are all for the same program and the video player must decide on only one icon to display. When icon elements represent more than one program, one icon from each program should be displayed.

The video player can use its own business rules to decide which icon to display, along with any specific program recommendations. For example, when multiple AdChoices icons are offered, the DAA program recommendation is to select the icon that is closest to the creative. To comply with the AdChoices program when multiple AdChoices icons are served, the video player must choose the icon closest to the creative.

If no other rules govern the selection of which icon to display, the video player should choose the one closest to the creative. That is, if the `<Icon>` element is included within the Inline Ad, then that icon is the closest to the creative. However, if the Inline Ad contains no <Icon> element, but the last Wrapper Ad in a chain of Wrappers did contain the `<Icon>` element, then the icon from that last Wrapper Ad is the one closest to the creative.

When multiple icons from more than one icon program is included in a chain of Wrapper ads, the video player must decide which icon from each program should be displayed. Again, the video player can use its own business rules; however, the icons must not overlap each other. If all program icons use the same `xPosition` and `yPosition` values, the video player can use `width` and `height` attribute values to offset coordinates relative to the display area of the Ad creative.

**Video Player Implementation Note**
> A video player may not be able to display an Icon but should make every attempt to do so.

### cons in NonLinear and Companion Ads
The existing VAST elements for `<NonLinearAds>` and `<CompanionAds>` can each include multiple `<NonLinear>` or `<Companion>` elements, respectively, which enables ad servers to include icons with these creative types without using the `<Icon>` element.

The following example of a creative element shows how an industry icon can be implemented for
NonLinear ads:

```xml
<Creative>
  <NonLinearAds>
    <NonLinear>
      <!--link to NonLinear creative-->
    </NonLinear>
    <NonLinear>
      <!--link to industry icon--> 
    </NonLinear>
  </NonLinearAds> 
</Creative>
```