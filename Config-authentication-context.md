## AuthenticationContext

AuthenticationContext is the main construct in ADAL JS which represents a connection to Azure AD.
You can initialize an instance of AuthenticationContext with configurable options as follows:

```js
window.config = {
   clientId: 'g075edef-0efa-453b-997b-de1337c29185'
};

var authContext = new AuthenticationContext(config);
```

### Configurable options

The minimum config required is the clientId of the application registered with Azure AD. The other configurable options for AuthenticationContext are:

* `tenant` - The ID or domain name of the Azure AD tenant used for authentication. The default value is 'common' which allows multi-tenant authentication.

* `clientId` - The application ID assigned to your app by Azure AD during registration.

* `redirectUri` - The URI for Azure AD to redirect back with tokens after authenticating the user. Defaults to application root page at window.location.href.

* `instance` - The endpoint of the Azure AD instance for authentication requests. Defaults to 'https://login.microsoftonline.com/'.

* `cacheLocation` - ADAL caches tokens in the browser storage which defaults to 'sessionStorage'. You can set this to either 'localStorage' or 'sessionStorage'.

* `endpoints` - Collection of {API URI-ResourceId} used by adal-angular for automatically attaching tokens when intercepting web API calls. Defaults to 'null'.

* `anonymousEndpoints` - Array of routes or API URIs for which adal-angular will not attach a token on outgoing requests to these endpoints. Defaults to 'null'.

* `popUp` - Set this to true to enable login in a pop-up window instead of a full page redirect. Defaults to 'false'.

* `localLoginUrl` - Set this to allow adal-angular library to redirect the user to your custom login page when protecting routes requiring login. Defaults to 'null'.

* `displayCall` - Set this to a user defined function for handling or customizing the navigation to Azure AD endpoint during login.
Defaults to 'null'.

* `postLogoutRedirectUri` - ADAL redirects the user to postLogoutRedirectUri after logout. Defaults is 'redirectUri'.

* `logoutUri` - ADAL allows you to configure a custom URI where the logout request needs to be made. By default ADAL makes log out requests to 'https://login.microsoftonline.com/'.

* `expireOffsetSeconds` - If the cached token is about to be expired in the expireOffsetSeconds (in seconds), ADAL will renew the token instead of using the cached token. Defaults to 300 seconds.

* `loadFrameTimeout` - This is the number of milliseconds of inactivity in the Iframe before a token renewal response from Azure AD is considered timed out. The default value is 6 seconds.

* `correlationId` - Set this to a unique identifier used to map the request with the response for debugging purposes. Defaults to RFC4122 version 4 guid (128 bits).

* `extraQueryParameter` - This config allows you to pass additional query string parameters in the authorization requests to Azure AD.
For example, you can pass a login hint to Azure AD to use an select a specific user session as `{extraQueryParameter: 'login_hint=<upn>'}`.
