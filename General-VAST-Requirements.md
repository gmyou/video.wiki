# General VAST Requirements

In VAST 3.0, three general areas of VAST technology must be supported regardless of which VAST ad formats are supported. These three areas of technology are:
* **VAST Wrapper Ads (Ad Server Redirects)**: 여러 광고 게재 시스템이 관련 될 때 플랫폼 간 상호 운용성을 지원합니다.
* **Error Reporting**: 업계 전반에 걸쳐 향상된 진단 기능을 제공하여 사용자 및 시스템 관련 전반적인 오류를 줄이고 전반적인 비디오 광고 환경을 개선합니다.
* **Industry Icon Support**: OBA 자율 규제 및 아이콘 사용을 요구하는 기타 활동을 지원합니다.
The following sections provide details about supporting these three areas of VAST Technology.

## Using VAST Wrapper Ads for Ad Server Redirects
래퍼 광고는 한 광고 서버가 동영상 플레이어를 다른 보조 광고 서버로 리디렉션하여 광고, 여러 광고 또는 다른 VAST 래퍼를 검색하는 방법을 제공합니다.

One ad server may redirect to another for a variety of reasons:

* 첫 번째 광고 서버가 인벤토리를 채울 특정 광고주 캠페인을 선택했습니다. 이 경우 리디렉션은 보조 광고 서버가 특정 광고 캠페인의 특정 광고를 반환하도록 지시합니다.
* 첫 번째 광고 서버는 단일 광고 또는 전체 광고 모음에 대한 특정 인벤토리 부분을 보조 광고 서버에 위임하여 양 당사자간에 확정 된 계약 내에있는 광고를 채 웁니다.
* 광고 서버에는 반환 할 광고가 없을 수 있으며 backfill 공급자에게 리디렉션을 반환 할 수 있습니다. 

The following sections describe VAST Wrapper responses in detail.

### General Wrapper Structure
VAST 래퍼는 동영상 플레이어를 광고의 리소스 파일에 대한 보조 위치로 리디렉션하는 데 사용되며 VAST 응답으로 리디렉션 할 수도 있습니다. 래퍼에서 추적 이벤트를 사용하면 최종적으로 표시되는 광고에 대한 노출 수 및 상호 작용을 추적 할 수 있습니다.

The structure of a Wrapper Ad is illustrated in the diagram below. Dotted lines show optional elements.

![General Wrapper Structure](https://github.com/gmyou/video/blob/master/asset/wiki/2.4.1.1.png?raw=true)

Directly under the <Wrapper> element are three required elements:
* `<AdSystem>`: The name of the system serving the VAST Wrapper response; the attribute version can be used to identify the VAST version used by the system
* `<Impression>`: Contains a URI to a tracking resource that is requested when the Inline Ad is displayed
* `<VASTAdTagURI>`: The redirecting URI to the next VAST response Three optional elements are also available:
* `<Creatives>`: Contains a creative element, which describe the Wrapper Ad creative
* `<Error>`: A URI to a tracking resource that is requested when an error has occurred either in the
Wrapper itself, any subsequent Wrappers, or in the final Inline Ad.
* `<Extensions>`: A custom XML extension; when used, a custom element should be nested under
`<Extensions>` to help separate custom XML elements from VAST elements. The following example includes a custom xml element within the Extensions element.
`<Extensions> <CustomXML>...</CustomXML></Extensions>`