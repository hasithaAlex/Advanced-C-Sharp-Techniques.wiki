C# provides a mechanism, called an attribute, for adding declarative information about types. Attributes are somewhat similar to the concept of annotations in Java. Extra information about a type is placed inside declarative tags that precede the type definition.

<pre>
public class Utilities : System.Web.Services.WebService
{
    [System.Web.Services.WebMethod]  // Attribute 
    public string GetTime()
    {
        return System.DateTime.Now.ToShortTimeString();
    }
}
</pre>

Adding the WebMethod attribute makes the .NET Framework automatically take care of the XML/SOAP interchange necessary to call this function. Calling this Web service retrieves the following value:

<?xml version="1.0" encoding="utf-8" ?>
<string xmlns="http://tempuri.org/">7:26 PM</string>
