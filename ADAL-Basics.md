### Prerequisites

Before using ADAL JS, follow the instructions to [register your application](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications) on the Azure portal. Also, make sure to [enable the OAuth 2.0 implicit flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications#enabling-oauth-20-implicit-grant-for-single-page-applications) which is used by ADAL JS to get tokens.


### Installation

Please refer [Installation](Installation)


### Include a reference to ADAL (In JavaScript)

You can use ADAL JS as follows in a plain JavaScript application without any frameworks.Include a reference to adal.js in your main application index page before your application scripts.
```html
    <script src="App/Scripts/adal.js"></script>
    <script src="App/Scripts/app.js"></script>
```

### Initialization of ADAL

Please refer [Configure AuthenticationContext](Config-authentication-context)


Initialize ADAL authentication context with the Azure AD app registration coordinates at config time. The minimum required config to initialize ADAL is:
```js
    window.config = {
       clientId: "Your application's client_id"
    };
    var authContext = new AuthenticationContext(config);
```    
 
   
### Calling Login APIs
Please refer [Login APIs](Login-methods)


### Calling Acquire Token APIs    
Please refer [acquire tokens](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Acquire-tokens)


Refer this [sample](https://github.com/Azure-Samples/active-directory-javascript-singlepageapp-dotnet-webapi) for a full implementation example.
