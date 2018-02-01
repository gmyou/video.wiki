## Error Reporting
The `<Error>` element enables the video player to provide feedback to ad servers when an Ad cannot be served. In VAST 3.0, detailed error codes and specifications for format are provided to enable detailed error logging for better ad serving diagnostics.

Providing more detailed error codes enables stronger diagnostics and enables better technology development over time. If ad servers can collect more detailed information about why their ads or specific creative couldn’t be served, they can improve their systems to produce fewer errors.

The `<Error>` element is an optional element nested within the `<InLine>` or `<Wrapper>` element. It is used to track errors for an Ad. An error for an Inline Ad that is part of a chain of wrapper ads will produce an error for each of the wrappers used to serve the Inline Ad.

An `<Error>` element is also provided at the root VAST level and is primarily used to report a “No Ad” response. See section 2.4.2.4 for more information.

### Ad Server Details: <Error> Element
An `<Error>` element includes a URI that provides a tracking resource for the error. This error- tracking resource is called when the video player is unable to display the Ad.

The following example is a sample VAST response that includes the `<Error>` element for an Inline Ad.

```xml
<InLine>
  ...
  <Error>
    <![CDATA[http://adserver.com/error.gif]>
  </Error>
  ... 
</InLine>
```

If the ad server wants to collect more specific details about the error from the video player (as listed in section 2.4.2.3), an [ERRORCODE] macro can be included in the URI.

### Video Player Details
If an error occurs while trying to load an Ad and the <Error> element is provided, the video player must:

* Request the error source file using the URI provided.
* Replace the [ERRORCODE] macro, if provided, with the appropriate error code listed in the table in section 2.4.2.3. At a minimum, error code 900 (Unidentified error) can be used, but a more specific error code benefits all parties involved.

If the Ad was served after a chain of Wrapper Ad responses, the video player must also return error details as listed above for each Wrapper response that also includes error parameters. Macro responses must be correctly percent-encoded per RFC 3986.

The following table lists VAST 3.0 error codes and their descriptions.

### VAST Error Codes Table

| Code | Description |
|:--:|--|
| 100 | XML parsing error. |
| 101 | VAST schema validation error. |
| 102 | VAST version of response not supported. |
| 200 | Trafficking error. Video player received an Ad type that it was not expecting and/or cannot display. |
| 201 | Video player expecting different linearity. |
| 202 | Video player expecting different duration. |
| 203 | Video player expecting different size. |
| 300 | General Wrapper error. |
| 301 | Timeout of VAST URI provided in Wrapper element, or of VAST URI provided in a subsequent Wrapper element. (URI was either unavailable or reached a timeout as defined by the video player.) |
| 302 | Wrapper limit reached, as defined by the video player. Too many Wrapper responses have been received with no InLine response. |
| 303 | No Ads VAST response after one or more Wrappers. |
| 400 | General Linear error. Video player is unable to display the Linear Ad. |
| 401 | File not found. Unable to find Linear/MediaFile from URI. |
| 402 | Timeout of MediaFile URI. |
| 403 | Couldn’t find MediaFile that is supported by this video player, based on the attributes of the MediaFile element. |
| 405 | Problem displaying MediaFile. Video player found a MediaFile with supported type but couldn’t display it. MediaFile may include: unsupported codecs, different MIME type than MediaFile@type, unsupported delivery method, etc. |
| 500 | General NonLinearAds error. |
| 501 | Unable to display NonLinear Ad because creative dimensions do not align with creative display area (i.e. creative dimension too large). |
| 502 | Unable to fetch NonLinearAds/NonLinear resource. |
| 503 | Couldn’t find NonLinear resource with supported type. |
| 600 | General CompanionAds error. |
| 601 | Unable to display Companion because creative dimensions do not fit within Companion display area (i.e., no available space). |
| 602 | Unable to display Required Companion. |
| 603 | Unable to fetch CompanionAds/Companion resource. |
| 604 | Couldn’t find Companion resource with supported type. |
| 900 | Undefined Error. |
| 901 | General VPAID error. |

### No Ad Response
When the ad server does not or cannot return an Ad, the VAST response should contain only the root <VAST> element with optional `<Error>` element, as shown below:
```xml
<VAST version=”3.0”> <Error>
<![CDATA[http://adserver.com/noad.gif]> </Error>
</VAST>
```
The VAST `<Error>` element is optional but if included, the video player must send a request to the URI provided when the VAST response returns an empty InLine response after a chain of one or more wrapper ads. If an [ERRORCODE] macro is included, the video player should substitute with error code 303.

Besides the VAST level `<Error>` resource file, no other tracking resource requests are required of the video player in a no-ad response in either the Inline Ad or any Wrapper ads.