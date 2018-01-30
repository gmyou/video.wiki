player situations including some of the following: 
* Video players in **web pages**
* Video players in **mobile-optimized web pages**
* Video players in **mobile applications**
* Video players in **Internet-connected TVs**
* Video playback through **IPTV** or **other set-top-box environments**

# How VAST Works 
> 일반적으로 VAST에서 지원하는 광고 게재 프로세스에는 동영상 플레이어에서 동영상 광고를 요청하고 VAST 응답을 표시하며 광고 노출 및 기타 이벤트에 대한 추적 정보를 서버로 다시 보냅니다. 이 작업은 동영상 플레이어와 광고 서버 (일반적으로 게시자)간에 또는 동영상 플레이어와 여러 광고 서버간에 직접 수행 할 수 있습니다.

## Single AD Server
![how_vast_works_on_single_server](https://github.com/gmyou/video/blob/master/asset/wiki/1.1.png?raw=true)

1. VAST Request: 동영상 플레이어는 VAST 응답을 위해 광고 서버에 Call한다.
2. VAST Inline Response: 광고 서버는 VAST 인라인 응답으로 응답합니다. 광고를 표시하고 추적하는 데 필요한 미디어 파일 및 추적 URI을 포함한다.
3. Tracking URIs Pinged: 비디오 플레이어는 추적 URI에서 추적 리소스를 요청합니다. 관련 이벤트가 광고에서 발생할 때 제공됩니다.

## Mulit AD Server

![how_vast_works_on_multi_server](https://github.com/gmyou/video/blob/master/asset/wiki/1.1-1.png?raw=true)

1. VAST Request: The video player sends a request to the primary ad server.
2. VAST Redirect: 캠페인을 설정하는 동안 광고 대행사 (대행사 또는 네트워크)가 보조 광고 서버에서 리소스를 식별하는 VAST 래퍼 응답을 보냅니다. 다음 예는 VAST 래퍼 응답의 일부입니다.:
```xml
<VAST> <Ad> <Wrapper> ... <VASTAdTagURI>
http://SecondaryAdServer.vast.tag
</VASTAdTagURI> ...</Wrapper> </Ad> </VAST>
```
3. VAST Request: VAST 응답을 구문 분석 한 후 동영상 플레이어는 2 단계의 기본 VAST 응답에 제공된 URI를 사용하여 보조 광고 서버에 요청을 보냅니다..
4. VAST Inline Response: 보조 광고 서버는 광고를 게재하는 데 필요한 모든 세부 정보가 포함 된 VAST 응답을 보냅니다. 아래 예는 인라인 응답에 사용 된 개요 VAST 요소를 보여줍니다.:
```xml
<VAST> <Ad> <InLine>
...
</InLine> </Ad> </VAST>
```
5. Tracking URIs Pinged: 광고에 대해 지정된 이벤트를 트리거하면 제공된 각 추적 URI를 사용하여 각 광고 서버에 통지됩니다.

> 위의 시나리오에서는 두 개의 광고 서버가 관련되어 있습니다. 이 시나리오는 일반적으로 하나 이상의 공급 업체 광고 서버가 프로세스의 일부가되고 두 당사자가 모든 추적 정보를 수신하려는 경우에 발생합니다.

> 이 광고 게재 시나리오는 두 개의 광고 서버를 넘어 쉽게 확장 될 수 있습니다. 보조 광고 서버는 다른 광고 서버를 가리키는 VAST 래퍼로 응답 할 수 있습니다. 그러나 결국 체인의 마지막 광고 서버는 VAST InLine 응답으로 응답해야합니다.