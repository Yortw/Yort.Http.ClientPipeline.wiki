# Summary
Makes an HTTP call with the PATCH verb. Similar to the native GetAsync/PostAsync/DeleteAsync methods.

# Sample
```c#
var client = new HttpClient();
await client.PatchAsync(new Uri("http://www.myserver.com/endpoint"), new StringContent("{ id: 1, name: \"test\" }"));
```