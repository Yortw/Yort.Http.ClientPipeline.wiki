# Summary
Makes an HTTP call with the OPTIONS verb. Similar to the native GetAsync/PostAsync/DeleteAsync methods.

# Sample
```c#
var client = new HttpClient();
await client.OptionsAsync(new Uri("http://www.myserver.com/endpoint"));
```