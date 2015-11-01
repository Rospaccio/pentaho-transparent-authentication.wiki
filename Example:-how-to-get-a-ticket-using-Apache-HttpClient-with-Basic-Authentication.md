In order to get a ticket from the PentahoTransparentAuthentication plugin, your request must be authenticated (i.e.: it must carry, in some form, the username and the password of an existing Pentaho account). 

The quickest and easiest way to do that is by employing request parameter authentication.

**[Be careful with this approach, since it introduces some security risks**: you can use it for development, testing and/or quick prototyping, but we strongly discourage you to use it in a production environment].

With this method, you can authenticate the request with two HTTP parameters: `userid `and `password`. This authentication method is **disabled** by default in Pentaho. It can be enabled by editing the `security.properties` file contained in `pentaho-solutions/system`, and changing the value of `requestParameterAuthenticationEnabled `from false to **true**:

    provider=jackrabbit
    requestParameterAuthenticationEnabled=true

Once this is done, you can include the aforementioned parameters, either in the query string or in the body. In the second case, the content type should be set to `application/x-www-form-urlencoded`.
This is how a GET request, with the parameters put in query string, could look like:

    https://<pentaho-base>/pentaho/Login?generate-ticket=1&app=showcase&username=user0.2&userid=admin&password=password"

A more secure method, and one that is also enabled by default, is Basic Authentication. To trigger this kind of authentication, the request must have an header that encodes username and password. Something that looks like this:

    Authorization: Basic YWRtaW46cGFzc3dvcmQ=


