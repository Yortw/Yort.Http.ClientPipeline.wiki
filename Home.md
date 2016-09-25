Welcome to the Yort.Http.ClientPipeline wiki!

The Yort.Http.ClientPipeline library is a set of message handlers and filters for used with System.Net.Http.HttpClient and Windows.Web.HttpClient.

# Handlers & Filters 
## Authorisation
* [OAuth 2](OAuth2Handler.md)

## Caching & Efficiency
* [Compressed Requests](CompressedRequestsHandler)
* [Throttled Concurrent Requests](ThrottlingHandler)

## Response Code Handling
* [Insecure Redirection Handler](RedirectHandler)
* [Service Unavailable Retry Handler](ServiceUnavailableRetryHandler)
* [Too Many Requests  Retry Handler](TooManyRequests)

## Other
* [Dynamic Request Headers](DynamicRequestHeadersHandler)
* [Mock Handler](MockHandler)

# Content & Media Types
* [Media Type Constants](MediaTypes)

# Infrastructure
## Conditionals
* [And Request Condition](AndRequestCondition)
* [Authority Request Conditional](AuthorityRequestCondition)
* [IRequestCondition](IRequestCondition)
* [Or Request Condition](OrRequestCondition)
* [Request Content Media Type Condition](RequestContentMediaTypeCondition)

## Credentials & Providers
* [ICredentialProvider](ICredentialProvider)
* [ICredentials](ICredentials)
* [Simple Credential Provider](SimpleCredentialProvider)
* [Simple Credentials](SimpleCredentials)

## General Infrastructure
* [IRedirect Cache](IRedirectCache)
* [Redirect Cache](RedirectCache)

# Extension Methods
* [HttpClient Extensions](HttpClientExtensions)
* [HttpHeader Extensions](HttpHeaderExtensions)
* [HttpStatusCode Extensions](HttpStatusCodeExtensions)





