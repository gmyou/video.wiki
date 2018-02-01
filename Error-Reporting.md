## Error Reporting
The `<Error>` element enables the video player to provide feedback to ad servers when an Ad cannot be served. In VAST 3.0, detailed error codes and specifications for format are provided to enable detailed error logging for better ad serving diagnostics.

Providing more detailed error codes enables stronger diagnostics and enables better technology development over time. If ad servers can collect more detailed information about why their ads or specific creative couldn’t be served, they can improve their systems to produce fewer errors.

The `<Error>` element is an optional element nested within the `<InLine>` or `<Wrapper>` element. It is used to track errors for an Ad. An error for an Inline Ad that is part of a chain of wrapper ads will produce an error for each of the wrappers used to serve the Inline Ad.

An `<Error>` element is also provided at the root VAST level and is primarily used to report a “No Ad” response. See section 2.4.2.4 for more information.

### Ad Server Details: <Error> Element
An `<Error>` element includes a URI that provides a tracking resource for the error. This error- tracking resource is called when the video player is unable to display the Ad.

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