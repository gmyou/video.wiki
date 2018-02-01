# Ad Pods
광고 모음은 연속적으로 재생되는 일련의 선형 광고입니다. TV 광고 중단은 광고 모음의 예입니다. 광고 모음은 TV와 같은 광고 환경을 만들기 위해 긴 형식의 비디오에서 주로 사용됩니다.

## Ad Pods and Stand-Alone Ads
광고 모음은 '<Ad>'요소가 여러 개있는 단일 VAST 응답으로 설명되며 각 요소는 고유 한 시퀀스 속성을 가지며 1로 시작하고 순차적으로 번호가 매겨집니다. 선형 광고 만이 포드를 구성 할 수 있으며 시퀀스 번호가있는 모든 `<Ad>` 요소는 포드의 일부입니다. 이 요구 사항의 예외는 포드의 마지막 광고가 선형 광고 이외에 비선형 광고 소재를 포함 할 수 있다는 것입니다. 시퀀스 번호가없는 모든 '<Ad>'요소는 광고 모음의 일부가 아니며 독립 실행 형 광고로 간주됩니다.

다음 다이어그램은 광고 포드의 일부인 3 개의 순차적 광고와 1 개의 독립형 광고로 이루어진 VAST 응답 구조를 나타냅니다. 다이어그램에는 선형 광고 이외에 비선형 광고 소재가 포드의 마지막 광고에 포함될 수있는 방법도 나와 있습니다.

![](https://github.com/gmyou/video/blob/master/asset/wiki/2.3.5.1.png?raw=true)

A Pod of ads is intended to be played in sequence and in its entirety. In this format, a VAST response can contain only one Ad Pod. Stand-alone ads can be considered part of an “ad buffet” from which a video player can choose as many or as few ads as needed in a given circumstance. Stand-alone ads may be provided as a secondary choice when the Ad Pod cannot play or when a particular Ad in the Pod cannot play. When an Ad Pod follows a Wrapper, attributes can be used to managed which ads should be played and are described in section 2.4.1.2

When the Ad Pod is served as a singular Inline response (without a Wrapper), playing the Pod or selecting one or more stand-alone ads from the buffet is left to the video player’s discretion and may involve instructions passed to the player by mechanisms outside of the scope of VAST. The IAB VMAP guideline includes such an option. See section 3.1 and the IAB VMAP guideline document for more information.

## Playing a Pod of Ads
When electing to play a Pod of ads returned by the ad server, the video player should play the ads in the Pod in the prescribed sequence and should play as many of the ads as possible. The player may elect not to play all of the ads (truncating the Pod from the end) if either: the ads cannot be played because they cannot physically fit into the stream (such as when time is limited in a live stream) or if the entire Pod of ads returned by the ad server violated any limits specified by the calling video player (i.e. number of ads to return, or maximum Pod duration).

When an Ad Pod is the result of following a VAST `<Wrapper>` the same impression and tracking URIs in the VAST `<Wrapper>` are called as each Ad is played in the Pod.

Should an Ad in a Pod fail to play after a “no ad” response from a secondary ad server, the video player should substitute an un-played stand-alone Ad from the response. See section 2.4.2.4 for details on a no ad response.

## Ad Pod Example

In the following VAST example, the first three `<Ad>` elements form the Pod; the last two are stand-alone ads. The video player must choose between displaying the three-ad Pod, or one or more of the standalone ads. Within the VAST response, the three elements of the Pod need not appear in the right order or back to back, but the video player must find and display Pod ads sequentially.
```xml
<VAST>
  <Ad sequence=1>...</Ad>
  <Ad sequence=2>...</Ad> 
  <Ad sequence=3>...</Ad> 
  <Ad>...</Ad>
  <Ad>...</Ad>
</VAST>
```