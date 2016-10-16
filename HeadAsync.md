# Summary
Makes an HTTP call with the HEAD verb. Similar to the native GetAsync/PostAsync/DeleteAsync methods.

# Sample
```c#
var client = new HttpClient();
await client.HeadAsync(new Uri("http://www.myserver.com/endpoint"));
```