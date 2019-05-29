# Ergo REST API

An Ergo node provides a REST API accessible via HTTP. The full API specification (in OpenAPI format) is available [here](https://github.com/ergoplatform/ergo/blob/master/src/main/resources/api/openapi.yaml). 

## Accessing the API

For default settings, the API is available at [`127.0.0.1:9052`](https://127.0.0.1:9052). You can use swagger at [`127.0.0.1:9052/swagger`](http://127.0.0.1:9052/swagger) to make API requests. To access protected API routes (such as for wallet), you must provide your secret phrase in the request headers `[api_key, Content-Type]`, or click the `Authorize` button in swagger and enter your secret there.

## Setting an API key

For accessing any protected methods you must configure `apiKeyHash` parameter in the node configuration file:

   `scorex.restApi.apiKeyHash = "1111"`

   It is the hex-encoded Blake2b256 hash of your secret phrase that will be used to authenticate your API requests. You can use this [script](https://gist.github.com/oskin1/704ef3fba8d40bb1e7691919bf1e9cf9/) or any other script to calculate blake2b hash for this purpose (but please ensure that your secret phrase remains secret and is not sent to any untrusted services). 

The following REST API endpoint also provides a (non-protected) method to compute this:

   [`/utils/hashBlake2b`](http://127.0.0.1:9052/swagger#/utils/hashBlake2b)


