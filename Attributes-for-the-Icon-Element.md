### Attributes for the `<Icon>` Element
The `<Icons>` element was designed to support multiple industry initiatives that involve icons. The most prevalent initiative at the release of VAST 3.0 was the AdChoices program in the US. However, other programs exist and future programs may develop.

To support multiple icon programs, the `<Icons>` element may include multiple <Icon> elements. Each <Icon> element includes attributes to tell the video player how to display the icon when multiple icons are included as well as what to do when multiple icons of the same program are served with an Ad (as when a chain of wrapper ads each include their own icons). Details about handling precedence and icon collisions can be read in section 2.4.3.6. Required attributes indicate program, size and display location. Addition optional attributes enable other details for the video player.

The following <Icon> element attributes are required:

* **program**: Identifies the industry initiative that the icon supports. When icon elements of multiple programs are served in a chain of Wrapper ads, the video player uses this information to display only one icon from each program.
* **height**: The height (in pixels) of the icon to be overlaid on the Ad.
* **width**: The width (in pixels) of the icon to be overlaid on the Ad.
* **xPosition**: The horizontal alignment location (in pixels) that the video player uses to place the top-left
corner of the icon relative to the ad display area (not necessarily the video player display area). Accepted values are “left,” “right,” or a numeric value (in pixels). A value of “0” (zero) is the leftmost point of the ad display area.
* **yPosition**: The vertical alignment location (in pixels) that the video player uses to place the top-left corner of the icon relative to the ad display area (not necessarily the video player display area). Accepted values are “top,” “bottom,” or a numeric value (in pixels). A value of “0” (zero) is the topmost point of the ad display area.