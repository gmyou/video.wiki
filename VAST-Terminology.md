# VAST Terminology

As the video advertising industry has evolved, certain terminology has gained widespread adoption. The following definitions represent some of that terminology as it relates to video ad serving discussed in this document.

**Ad Pod**: An ad Pod is sequence of Linear ads played back-to-back, like a commercial break with multiple ad spots on TV.

**Companion Ad**: Commonly a display banner or rich media ad that appears on the page outside of the video player. Companion ads may remain on the page after the related in-stream ad ends. A Companion ad can also be a skin that wraps the video experience.

**Clickthrough**: A URL for page that opens when a user clicks the ad creative.

**InLine Ad**: A VAST ad response that contains all the information needed to display the video ad. No
additional calls to other ad servers are needed after a VAST InLine ad response is received.

**In-Stream Ad**: Any ad that appears inside a streaming video player, whether it’s an image overlay or a Linear video ad, such as an ad that plays in a 30 second ad spot.

**Linear Ad**: Linear ads are like TV commercials and can appear before the content video plays (pre-roll), during a break in the content video (mid-roll), or after the content video ends(post-roll). Linear ads may be video, rich media or still image ads. Using an API or other technology, Linear ads can be interactive and ad duration can be extended when a user interacts.

**Master Ad**: For video ad campaigns that include an in-stream ad plus one or more Companion ads, the in-stream portion of the ad unit is referred to as the master ad. In this master-companion relationship, the master ad must always be shown.

**Nonlinear Ad**: An in-stream ad that appears concurrently with the video content playback. Nonlinear ads usually cover the bottom or top fifth of the video player and can be text, image or interactive ads. Using an API or other technology, the video player may allow user-initiated interaction in a nonlinear ad to stop content video playback. Nonlinear ads can only appear at some point between content video start and end (mid-roll positions) and generally disappear after 10-20 seconds if there is no interaction.

**Overlay Ad**: A nonlinear ad format in which an image or text displays on top of video content. Overlay ads are commonly referred to as simply “nonlinear ads;” however nonlinear ads may also include non- overlay formats that are served within the video player but without covering any video content.

**Primary Ad Server**: The first ad server that the video player calls to for ad content. The primary ad server is usually the ad server used by the publisher.

**Secondary Ad Server**: The ad server that the video player calls after receiving a VAST redirect (wrapper ad) from the primary ad server. Secondary ad servers may include agency or ad network ad servers. Also, secondary ad servers may redirect the video player to a third ad server and the third ad server may redirect to a fourth, and so on. Eventually, an ad server must provide a VAST response that includes all the creative elements needed to display the ad.

**VAMG**: Video Ad Measurement Guidelines is an IAB guideline that defines the set of events that should be tracked when a video ad is played.

**VAST**: The Video Ad Serving Template is an IAB guideline and XML schema that describes the XML structure for a video ad response. VAST enables ad responses to come from any ad server.
VAST Redirect: A VAST ad response that points to another VAST response (sometimes referred to as the downstream VAST response).

**VAST Tag**: A URI that returns a VAST response when called.

**Video Ad**: Any ad displayed in the context of a video experience. A video experience may include in- banner video, in-text video, in-stream video and other formats. VAST applies only to in-stream video where a video player is used to manage the video experience independent of any other content. For example, video served within an ad banner is considered rich media and is NOT addressed in the VAST guideline.

**Video Player**: A video playback environment used to manage a video experience. Video players are provided by an Online Video Platform (OVP) vendor or can be custom-built by the publisher.

**VMAP**: Video Multi Ads Playlist is an IAB guideline that describes the XML structure for a playlist of video ads sent from an ad server to a video player.

**VPAID**: Video Player Ad Interface Definition is an IAB guideline that defines the communication protocols between an interactive ad and the video player that is rendering it.

**Wrapper**: in the context of VAST, a Wrapper is a response that provides a URI that the video player uses to call a secondary VAST response. The secondary response may be either another Wrapper or a VAST InLine response.