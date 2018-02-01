## Error Reporting
`<Error>`요소는 비디오 플레이어가 광고를 제공 할 수 없을 때 광고 서버에 피드백을 제공 할 수있게합니다. VAST 3.0에서는 상세한 오류 코드 및 형식 사양이 제공되어보다 자세한 광고 게재 진단을 위해 자세한 오류 로깅을 제공합니다.

보다 자세한 오류 코드를 제공하면보다 강력한 진단이 가능하며 시간이 지남에 따라 더 나은 기술 개발이 가능합니다. 광고 서버가 광고 또는 특정 광고 소재를 게재 할 수없는 이유에 대한 자세한 정보를 수집 할 수 있다면 오류를 줄이기 위해 시스템을 개선 할 수 있습니다.

`<Error>`요소는`<InLine>`또는`<Wrapper>`요소 내에 중첩 된 선택적 요소입니다. 광고의 오류를 추적하는 데 사용됩니다. 래퍼 광고 체인에 포함 된 인라인 광고에 오류가 발생하면 인라인 광고를 게재하는 데 사용되는 각 래퍼에 오류가 발생합니다.

`<Error>`요소는 루트 VAST 레벨에서도 제공되며 주로 "No Ad"응답을보고하는 데 사용됩니다. 자세한 정보는 2.4.2.4 절을 참조하십시오.

### Ad Server Details: <Error> Element
`<Error>`요소는 오류 추적 자원을 제공하는 URI를 포함합니다. 이 오류 추적 리소스는 동영상 플레이어가 광고를 표시 할 수 없을 때 호출됩니다.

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

광고가 일련의 래퍼 광고 응답 후에 게재 된 경우 동영상 플레이어는 오류 매개 변수도 포함하는 각 래퍼 응답에 대해 위에 나열된 오류 세부 정보를 반환해야합니다. 매크로 응답은 RFC 3986에 따라 정확하게 백분율로 인코딩되어야합니다.

The following table lists VAST 3.0 error codes and their descriptions.

### VAST Error Codes Table

| Code | Description |
|:--:|--|
| 100 | XML parsing error. |
| 101 | VAST schema validation error. |
| 102 | VAST version of response not supported. |
| 200 | Trafficking error. 동영상 플레이어가 기대하지 않았거나 표시 할 수없는 광고 유형을 수신했습니다. |
| 201 | Video player expecting different linearity. |
| 202 | Video player expecting different duration. |
| 203 | Video player expecting different size. |
| 300 | General Wrapper error. |
| 301 | Wrapper 요소에 제공된 VAST URI의 시간 초과 또는 후속 Wrapper 요소에 제공된 VAST URI의 시간 초과입니다. (URI를 사용할 수 없거나 동영상 플레이어가 정의한대로 시간 제한에 도달했습니다.) |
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