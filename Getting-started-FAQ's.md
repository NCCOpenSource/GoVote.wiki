Welcome to the GoVote wiki!

# Getting Started FAQ's

## What should my appsettings.json file reference?

### AzureADB2C parameters:

 ` "Instance": "https://login.microsoftonline.com/tfp/", `

*^This is the standard Microsoft address*

     "ClientId":    This is the application ID registered in B2C for the GoVote app 
    "MetadataAddress": "https://login.microsoftonline.com/<your Tenant ID>/v2.0/.well-known/openid-configuration?p=<Same as  SignUpSignInPolicyId entry>"

The GoVote application has the below permissions scope:
[![GoVoteAppRegScope](https://raw.githubusercontent.com/NCCOpenSource/GoVote/master/READMEImages/GOVoteAppRegScope.png "GoVoteAppRegScope")](https://raw.githubusercontent.com/NCCOpenSource/GoVote/master/READMEImages/GOVoteAppRegScope.png "GoVoteAppRegScope")


These quick start links in regards to B2C and app registration may be useful:

https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app
https://docs.microsoft.com/en-us/samples/azure-samples/active-directory-b2c-dotnetcore-webapp/an-aspnet-core-web-app-with-azure-ad-b2c/

### GraphAPI our settings :

    "GraphAPI": {  
        "applicationId":  is the application id for an application registered in  b2c tenant with read/write access AAD. We call ours graph API.
        "tenantId": "<tenant name >.onmicrosoft.com",
        "redirectUri": "http://www.google.com/home"# 

The permission scope for this are
B2C App Registration scope permissions to edit b2C AAD
[![B2C App Registration scope permissions](https://raw.githubusercontent.com/NCCOpenSource/GoVote/master/READMEImages/B2CGraphAADAppRegScope.png "B2C App Registration scope permissions")](https://raw.githubusercontent.com/NCCOpenSource/GoVote/master/READMEImages/B2CGraphAADAppRegScope.png "B2C App Registration scope permissions")

We have noticed that login.microsoftonline.com is being deprecated so you may find these links also useful:
https://azure.microsoft.com/en-gb/updates/b2c-deprecate-msol/
https://docs.microsoft.com/en-us/azure/active-directory-b2c/tokens-overview

We host the app in our standard azure AD tenant with the Azure resources administered though our normal Azure AD, i.e. the web app resource is not in the Azure B2C space

### What Redirect Uri;s are set on the app Registration in B2C AAD?

In our app registration there’s two reply URL’s for the live environment which are the landing page of the website and then the landing page of the website with /signin-oidc after it
app up and running now. 
 
### I can't access the admin screen once the app is running

 In order to access the admin page your user needs their job title set to  'MemberAdmin'. If when you go to  the  '/Admin page' and you still get an error, please check that as part of your user flow the correct claims have been enabled. In the Azure portal (B2C) there’s an option which asks you which claims you want to pull through which is part of the user flow used to login.

![Claim Rules Image](https://raw.githubusercontent.com/NCCOpenSource/GoVote/master/READMEImages/CliamRules.png)
