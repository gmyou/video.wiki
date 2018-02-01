## Macros
Sometimes ad servers would like to collect metadata from the video player when tracking event URIs are accessed. For example, the position of the video player playhead at the time a tracking event URI is accessed is useful to the ad server and is data that can only be known at the time of the prescribed tracking event. This data cannot be built into the URI at the time the VAST response is built and served.

The following macros enable the video player to provide certain details to the ad server at the time tracking URIs are accessed.

* **[ERRORCODE]**: replaced with one of the error codes listed in section 2.4.2.3 when the associated error occurs; reserved for error tracking URIs.
* **[CONTENTPLAYHEAD]**: replaced with the current time offset “HH:MM:SS.mmm” of the video content.
* **[CACHEBUSTING]**: replaced with a random 8-digit number.
* **[ASSETURI]**: replaced with the URI of the ad asset being played.

When replacing macros, the video player must correctly percent-encode any characters as defined by
RFC 3986.

VAST doesn’t provide any guidance on URI format, but using the `[CACHEBUSTING]` macro simplifies trafficking, enabling ad servers to easily search and replace the appropriate macro for cache busting.