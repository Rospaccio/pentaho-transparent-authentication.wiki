In order to get a ticket from the PentahoTransparentAuthentication plugin, your request must be authenticated (i.e.: it must carry, in some form, the username and the password of an existing Pentaho account). 

The quickest and easiest way to do that is by employing request parameter authentication, and then placing two parameters in your request: `userid `and `password`. This authentication method is **disabled** by default in Pentaho. It can be enabled by editing the `security.properties` file contained in `pentaho-solutions/system`, and changing the value of `requestParameterAuthenticationEnabled `from false to **true**:

    provider=jackrabbit
    requestParameterAuthenticationEnabled=true

Once this are done with this, you can authenticate the request by including the aforementioned data as HTTP parameters, either in the query string or in the body. In the second case, the content type shold be set to `application/x-www-form-urlencoded`:

    https://<pentaho-base>/pentaho/Login?generate-ticket=1&app=showcase&username=user0.2&userid=admin&password=password"

