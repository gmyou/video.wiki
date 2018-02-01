# General VAST Requirements

In VAST 3.0, three general areas of VAST technology must be supported regardless of which VAST ad formats are supported. These three areas of technology are:
• **VAST Wrapper Ads (Ad Server Redirects)**: enables cross-platform interoperability when multiple ad serving systems are involved.
• **Error Reporting**: enables improved diagnostics across the industry, reducing errors and improving the overall video ad experience for user and for the systems involved.
• **Industry Icon Support**: enables support for OBA Self-Regulation and other initiatives requiring the use of an icon.
The following sections provide details about supporting these three areas of VAST Technology.

## Using VAST Wrapper Ads for Ad Server Redirects
Wrapper ads provide a way for one ad server to redirect a video player to another, secondary ad server to retrieve an ad, multiple ads, or yet another VAST Wrapper.

One ad server may redirect to another for a variety of reasons:

* The first ad server has selected a specific advertiser campaign to fill the inventory. In this case the redirect instructs the secondary ad server to return specific ads from a particular ad campaign.
* The first ad server is delegating a specific piece of inventory for either a single ad or an entire Pod of ads to the secondary ad server to fill with any ads that are within an established agreement between the two parties.
* An ad server may have no Ad to return and may return a redirect to a backfill provider. 

The following sections describe VAST Wrapper responses in detail.

### General Wrapper Structure
A VAST Wrapper is used to redirect the video player to a secondary location for the Ad’s resource files and can also redirect to yet another VAST response. Using tracking events in the Wrapper, impressions and interactions can be tracked for the Ad that is eventually displayed.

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