## Multiple Tracking Events of the Same Type

The use of multiple tracking events of the same kind enables the ad server to share impression-tracking information with other ad serving systems such as a vendor ad servers employed by the advertiser. When multiple tracking events of the same type (i.e. multiple “start” events) are provided, the video player is required to request all events of the same type simultaneously or as close in time as possible. Any significant delay between requests may result in count discrepancies between ad serving systems.

**Video Player Implementation Note**
 
> If multiple tracking events of the same type are provided, the tracking resources for each must be requested at the same moment in time (or as close as possible in time). If any of the requests are delayed significantly, discrepancies may result in the participating ad serving system counts.

## Executable Media Files
VAST supports the case where the media file is an “executable file.” An executable media file is an ad built on code that must be executed in a runtime environment, such as Adobe FlashTM. Ad servers can use the executable file to specify creative with custom interactivity, or with custom tracking behavior. Most commonly (as of the release of this document), the executable file is a binary file designed to run in the Flash Player, or it’s a JavaScript file designed to be executed in a web browser. VAST can support these and any other executable file formats by identifying the format to the video player.

If an executable media file is identified for the creative in the VAST response, the video player needs to know the format of the file as well as how to communicate with it programmatically. Commonly the executable media file uses the IAB Video Player Ad Interface Definition (VPAID) API for communication with the video player although VAST can support any API. For more information on VPAID visit http://www.iab.net/vsuite/vpaid.

A VAST response that includes an executable media file should use `<MediaFile>` attribute type to contain the MIME type of the executable. For example, a Flash “SWF” file should use the type “application/x-shockwave-flash”, and a JavaScript file should use the type “application/x- javascript“. An executable `<MediaFile>` element should also specify the optional attribute apiFramework. If the appropriate apiFramework is missing but is needed to execute the media file, then the video player can ignore the media file. If other options are not available for displaying the Ad, the video player can ignore the Ad and should use the `<Error>` element to notify the ad server that the Ad could not be displayed.

The following xml example provides attribute values for a media file that is executed in Flash using VPAID as the interactive API.

```xml
<MediaFiles>
  <MediaFile id=1 delivery=”progressive” type=”application/x-shockwave- flash” width=640 height=480 apiFramework=”VPAID”>
...
  </MediaFile>
</MediaFiles>
```

## The Optional `<AdParameters>` Element

Some ad serving systems may want to send data to the media file when first initialized. For example, the media file may use ad server data to identify the context used to display the creative, what server to talk to, or even which creative to display. The optional `<AdParameters>` element for the Linear creative enables this data exchange.

The optional attribute xmlEncoded is available for the `<AdParameters>` element to identify whether the ad parameters are xml-encoded. If true, the video player must use xml to decode the data. Video players operating on earlier versions of VAST may not be able to xml-decode data, so data should only be xml-encoded when being served to video players capable of xml-decoding the data.

The `<AdParameters>` value in VAST should be wrapped in a CDATA block.

**General Implementation Note**
 
> The precise mechanism for passing the AdParameters information to the executable media for other APIs depends on the API framework that is used. In the case of VPAID, the AdParameters element is the only way to pass information from the VAST response into the VPAID object; no other mechanism is provided.