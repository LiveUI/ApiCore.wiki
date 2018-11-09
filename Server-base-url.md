### Use

To get the correct server base url value access an extension on your request.

```swift
let baseUrl: URL = req.serverUrl()
```

### Configuration

There are three ways to set a server base url which can be used for example for a link generation and similar.

> All the following options override any option mentioned underneath them.

* The highest for of setting is a ENV (Environmental) variable. By setting `APICORE_SERVER_URL` to `https://appstore.example.com` you override any other solution listed below.

* If ENV variable is not set, ApiCore will look into its config file, if none is defined than the default one placed in the root of the project.

* Should the value be missing in the config file, a default value of `http://localhost:8080` will be used.