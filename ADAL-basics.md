Before using ADAL JS, follow the instructions to [register your application](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications) on the Azure portal. Also, make sure to [enable the OAuth 2.0 implicit flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications#enabling-oauth-20-implicit-grant-for-single-page-applications) which is used by ADAL JS to get tokens.

## Installation

You have multiple ways of getting ADAL JS:

Via NPM:

    npm install adal-angular

*Note:* Currently there is one NPM package providing both the plain JS library (adal.js) and the AngularJS wrapper (adal-angular.js).

Via CDN:

    <!-- Latest compiled and minified JavaScript -->
    <script src="https://secure.aadcdn.microsoftonline-p.com/lib/1.0.17/js/adal.min.js"></script>
    <script src="https://secure.aadcdn.microsoftonline-p.com/lib/1.0.17/js/adal-angular.min.js"></script>

Via Bower:

    $ bower install adal-angular

## Usage

### In JavaScript

You can use ADAL JS as follows in a plain JavaScript application without any frameworks.

1. Include a reference to adal.js in your main application index page before your application scripts.

    ```html
    <script src="App/Scripts/adal.js"></script>
    <script src="App/Scripts/app.js"></script>
    ```

2. Initialize ADAL authentication context with the Azure AD app registration coordinates at config time. The minimum required config to initialize ADAL is:
    ```js
    window.config = {
       clientId: 'g075edef-0efa-453b-997b-de1337c29185'
    };
    var authContext = new AuthenticationContext(config);
    ```
    **Multi-Tenant config**

    By default, you have multi-tenant support. ADAL will set tenant to 'common', if it is not specified in the config. This allows any Microsoft account to authenticate to your application. If you are not interested in multi-tenant behavior, you will need to set the `tenant` property as shown below.

    ```js
    window.config = {
        tenant: "52d4b072-9470-49fb-8721-bc3a1c9912a1", // Optional by default, it sends common
        clientId: 'g075edef-0efa-453b-997b-de1337c29185'
    };
    ```
    If you allow multi-tenant authentication, and you do not wish to allow all Microsoft account users to use your application, you must provide your own method of filtering the token issuers to only those tenants who are allowed to login.

    **Cache Location config**

    Default storage location is sessionStorage, which keeps the tokens per session. You can specify localStorage in the config as well.

    ```js
    window.config = {
        clientId: 'g075edef-0efa-453b-997b-de1337c29185',
        cacheLocation: 'localStorage' // Default is sessionStorage
    };
    ```
    Tokens are accessible from JavaScript since ADAL.JS is using HTML5 browser storage. It is recommended to prompt users to login again for important operations in your app.
    You should also protect your site for XSS. Please check the article here: [https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet](https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet)

    You can read further details about the other [configurable options here](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Config-authentication-context).


3. You can then trigger the login and logout methods using the authentication context instance.
    ```js
    $signInButton.click(function () {
        authContext.login();
    });

    $signOutButton.click(function () {
        authContext.logOut();
    });
    ```

    Refer this [sample](https://github.com/Azure-Samples/active-directory-javascript-singlepageapp-dotnet-webapi) for a full implementation example.

4. Learn how to use ADAL JS to [acquire tokens](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Acquire-tokens) for APIs.

### In AngularJS

ADAL also provides an AngularJS wrapper as adal-angular.js. Below you can find a quick reference for the most common operations you need to perform in AngularJS applications to use ADAL JS.

1. Include references to angular.js libraries, adal.js, adal-angular.js in your main app page. The ADAL should be included after Angular, but before your application scripts as shown below.
    ```html
    <script src="/Scripts/angular.min.js"></script>
    <script src="/Scripts/angular-route.min.js"></script>
    <script src="/Scripts/adal.js"></script>
    <script src="/Scripts/adal-angular.js"></script>
    <script src="App/Scripts/app.js"></script>
    ```

2. Include a reference to the ADAL module in your app module.
    ```js
    var app = angular.module('demoApp', ['ngRoute', 'AdalAngular']);
    ```

    *Note:* When HTML5 mode is configured, ensure the $locationProvider hashPrefix is set

    ```js
    // using '!' as the hashPrefix but can be a character of your choosing
    app.config(['$locationProvider', function($locationProvider) {
    	$locationProvider.html5Mode(true).hashPrefix('!');
    }]);
    ```

    Without the hashPrefix set, the AAD login will loop indefinitely as the callback URL from AAD (in the form of, {yourBaseUrl}/#{AADTokenAndState}) will be rewritten to remove the '#' causing the token parsing to fail and login sequence to occur again.

3. Initialize ADAL with the AAD app coordinates at app config time. The minimum required config to initialize ADAL is:
    ```js
    adalAuthenticationServiceProvider.init({
            // clientId is the identifier assigned to your app by Azure Active Directory.
            clientId: "e9a5a8b6-8af7-4719-9821-0deef255f68e"
        },
        $httpProvider   // Optionally, pass http provider to inject request interceptor to attach tokens
    );
    ```
    - When the `$httpProvider` is provided, ADAL's interceptor will automatically add tokens for every outgoing call to an API. Any service invocation code you might have will remain unchanged.
    - `anonymousEndpoints`, introduced in version 1.0.10, is an array of values that will be ignored by the ADAL route/state change handlers. ADAL will not attach a token to outgoing requests that have these keywords or URI.


4. Define which routes you want to secure with ADAL by adding `requireADLogin: true` to their definition
    ```js
    $routeProvider.
        when("/todoList", {
            controller: "todoListController",
            templateUrl: "/App/Views/todoList.html",
            requireADLogin: true
        });

    ```
    Routes that *do not* specify the `requireADLogin=true` property are added to the `anonymousEndpoints` array automatically.


5. You can access properties of the currently signed in user with `userInfo` property. The `userInfo.profile` property provides access to the claims in the ID token received from AAD. The claims can be used by the application for validation, to identify the subject's directory tenant, and so on. The complete list of claims with a brief description of each value is here, [Claims in Azure AD Security Tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-scenarios).

    Furthermore, if you choose, in addition (or substitution) to route level protection you can add explicit login/logout UX elements as in this code snippet:

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Angular Adal Sample</title>
    </head>
    <body ng-app="adalDemo" ng-controller="homeController" ng-init="hmCtl.init()">
        <a href="#">Home</a>
        <a href="#/todoList">ToDo List</a>

        <!--These links are added to manage login/logout-->
        <div data-ng-model="userInfo">
            <span data-ng-hide="!userInfo.isAuthenticated">Welcome {{userInfo.userName}} </span>
            <button data-ng-hide="!userInfo.isAuthenticated" data-ng-click="logout()">Logout</button>
            <button data-ng-hide="userInfo.isAuthenticated" data-ng-click="login()">Login</button>

            <div>
                {{userInfo.loginError}}
            </div>
            <div>
                {{testMessage}}
            </div>
        </div>
        <div ng-view>
            Your view will appear here.
        </div>

        <script src="/Scripts/angular.min.js"></script>
        <script src="/Scripts/angular-route.min.js"></script>
        <script src="/Scripts/adal.js"></script>
        <script src="/Scripts/adal-angular.js"></script>
        <script src="App/Scripts/app.js"></script>
        <script src="App/Scripts/homeController.js"></script>
        <script src="App/Scripts/todoDetailController.js"></script>
        <script src="App/Scripts/todoListController.js"></script>
        <script src="App/Scripts/todoService.js"></script>
    </body>
    </html>
    ```
6. You have full control to trigger sign in, sign out and to handle events raised by ADAL for success or failure:

    ```js
    'use strict';
    app.controller('homeController', ['$scope', '$location', 'adalAuthenticationService', function ($scope, $location, adalAuthenticationService) {
        // this is referencing adal module to do login

        //userInfo is defined at the $rootscope with adalAngular module
        $scope.testMessage = "";
        $scope.init = function () {
            $scope.testMessage = "";
        };

        $scope.logout = function () {
            adalAuthenticationService.logOut();
        };

        $scope.login = function () {
            adalAuthenticationService.login();
        };

        // optional
        $scope.$on("adal:loginSuccess", function () {
            $scope.testMessage = "loginSuccess";
        });

        // optional
        $scope.$on("adal:loginFailure", function () {
            $scope.testMessage = "loginFailure";
            $location.path("/login");
        });

        // optional
        $scope.$on("adal:notAuthorized", function (event, rejection, forResource) {
            $scope.testMessage = "It is not Authorized for resource:" + forResource;
        });

    }]);
    ```
You can learn more about the ADAL Angular wrapper [here](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/ADAL-angular).
