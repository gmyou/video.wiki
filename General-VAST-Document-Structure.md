A VAST-compliant ad response is a well-formed XML document, compliant with XML 1.0 so that standard XML requirements such as character entities and `<!--XML comments-->` should be honored. It must also pass a schema check against the VAST 3.0 XML Schema Definition (XSD) that is distributed in conjunction with this document. Lastly, it must conform to certain additional dependencies that cannot be expressed in the VAST 3.0 XSD. These dependencies are outlined in this section and further described throughout this document.

# Declaring the VAST response
All VAST responses share the same general structure. Each VAST response is declared with <VAST> as its topmost element along with the version attribute indicating the official version with which the response is compliant. For example, a VAST 3.0 response is declared as follows:
```xml
<VAST version=”3.0”>
```
As with all XML documents, each element must be closed after details nested within the element are provided. The following example is a VAST response with one nested <Ad> element.
```xml
<VAST version=”3.0”> <Ad>
<!--ad details go here--> </Ad>
</VAST>