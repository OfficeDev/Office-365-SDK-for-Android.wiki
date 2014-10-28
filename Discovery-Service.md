To learn the proper base URL for accessing a user's OneDrive for Business files, call the Discovery Service. You can use the returned service endpoint URI as the base URL for the FilesClient.

```Java
final String baseUrl = "https://api.office.com/discovery/v1.0/me"
var client = new DiscoveryServiceClient(baseUrl, dependencyResolver); // configure resolver with token beforehand
ListenableFuture<ServiceInfo> odbService = client.getServices().getById("MyFiles@O365_SHAREPOINT").read();
Futures.addCallback( odbService, () -> {
   // use this as base URL: odbService.serviceEndpointUri
   // use this for OAuth Resource ID: odbService.serviceResourceId
})
```