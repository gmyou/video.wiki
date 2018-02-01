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