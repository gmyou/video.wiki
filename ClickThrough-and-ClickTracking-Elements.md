NonLinear and Companion creative that are of a `<StaticResource>` type (i.e. an image) need a way to provide a clickthrough URI that directs users to the advertiser’s Webpage when they click the ad. The VAST elements for `<NonLinearClickThrough>` and `<CompanionClickThrough>` enable advertisers to include a clickthrough URI for static image creative. In most cases, this clickthrough also provides tracking information that notifies appropriate parties that the ad was clicked.

However, using an API such as VPAID for communication between the video player and the ad unit, the ad unit may handle the clickthrough. The `<NonLinearClickTracking>` element for NonLinear creative and the `<CompanionClickTracking>` element for Companion creative enable tracking in this case.

Also, since only the InLine creative should provide a clickthrough, the click-tracking elements can be used to track clickthroughs in the InLine creative from a Wrapper response.
The table below describes which element to use for select static resource creative in VAST InLine and Wrapper responses.

| StaticResource Creative Type | InLine Creative | Wrapper Creative |
|:-------------|:-------------|:-----|
| NonLinear |
| Image | `<NonLinearClickThrough>` | `<NonLinearClickTracking>` |
| Flash with no apiFramework | `<NonLinearClickThrough>` | `<NonLinearClickTracking>` |
| Flash with apiFramework = clickTAG | `<NonLinearClickThrough>` | `<NonLinearClickTracking>` |
| Any static response <br>where the video palyer handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<NonLinearClickThrough>` | `N/A` |
| Any static response <br>where the ad unit handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<NonLinearClickThrough>` | `<NonLinearClickThrough>` |
| Companion* |
| Image | `<CompanionClickThrough>` | `<CompanionClickTracking>` |
| Flash with no apiFramework | `<CompanionClickTracking>` | `<CompanionClickTracking>` |
| Flash with apiFramework = clickTAG | `<CompanionClickTracking>` | `<CompanionClickTracking>` |
| Any static response <br>where the video palyer handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<CompanionClickThrough>` | `N/A` |
| Any static response <br>where the ad unit handles the click <br>(i.e. playerHandlersClick=false in VPAID) | `<CompanionClickThrough>` | `<CompanionClickThrough>` |

> When tracking clicks for Companion creative in a Wrapper that also include the creative resource files, then Companion creative should be treated as InLine creative and the <CompanionClickThrough> element should be used.