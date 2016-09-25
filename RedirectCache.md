# RedirectCache

## Summary
This class provides a basic, in-memory, non-persistent implementation of the [IRedirectCache](IRedirectCache.md) 
interface. It caches mappings between one URI and it's known redirect.

This implementation uses a ConcurrentDictonary to ensure thread safety.

This class is primarily used with the [InsecureRedirectionHandler](RedirectHandler.md), and is the default 
implementation used if none is provided by the caller.