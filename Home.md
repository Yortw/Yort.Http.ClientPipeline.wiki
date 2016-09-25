Welcome to the Yort.Http.ClientPipeline wiki!

The Yort.Http.ClientPipeline library is a set of message handlers and filters for used with System.Net.Http.HttpClient and Windows.Web.HttpClient.

# Handlers & Filters 
## Authorisation
* [OAuth 2](OAuth2Handler.md)

## Caching & Efficiency
* [Compressed Requests](CompressedRequestsHandler.md)
* [Throttled Concurrent Requests](ThrottlingHandler.md)

## Response Code Handling
* [Insecure Redirection Handler](RedirectHandler.md)
* [Service Unavailable Retry Handler](ServiceUnavailableRetryHandler.md)
* [Too Many Requests  Retry Handler](TooManyRequests.md)

## Other
* [Dynamic Request Headers](DynamicRequestHeadersHandler.md)
* [Mock Handler](MockHandler.md)

# Content & Media Types
* [Media Type Constants](MediaTypes.md)

# Infrastructure
## Conditionals
* [And Request Condition](AndRequestCondition.md)
* [Authority Request Conditional](AuthorityRequestCondition.md)
* [IRequestCondition](IRequestCondition.md)
* [Or Request Condition](OrRequestCondition.md)
* [Request Content Media Type Condition](RequestContentMediaTypeCondition.md)

## Credentials & Providers
* [ICredentialProvider](ICredentialProvider.md)
* [ICredentials](ICredentials.md)
* [Simple Credential Provider](SimpleCredentialProvider.md)
* [Simple Credentials](SimpleCredentials.md)

## General Infrastructure
* [IRedirect Cache](IRedirectCache.md)
* [Redirect Cache](RedirectCache.md)

# Extension Methods
* [HttpClient Extensions](HttpClientExtensions.md)
* [HttpHeader Extensions](HttpHeaderExtensions.md)
* [HttpStatusCode Extensions](HttpStatusCodeExtensions.md)





