[:arrow_left: Resource Naming](Resource-Naming)
|
[HTTP Status Codes :arrow_right:](HTTP-Status-Codes)

## What Is Idempotence?

Idempotence is a funky word that often hooks people. Idempotence is sometimes a confusing concept, at least from the academic definition.

From a RESTful service standpoint, for an operation (or service call) to be idempotent, clients can make that same call repeatedly while producing the same result. In other words, making multiple identical requests has the same effect as making a single request. Note that while idempotent operations produce the same result on the server (no side effects), the response itself may not be the same (e.g. a resource's state may change between requests).

The `PUT` and `DELETE` methods are defined to be idempotent. However, there is a caveat on `DELETE`. The problem with `DELETE`, which if successful would normally return a `200 (OK)` or `204 (No Content)`, will often return a `404 (Not Found)` on subsequent calls, unless the service is configured to "mark" resources for deletion without actually deleting them. However, when the service actually `DELETE`s the resource, the next call will not find the resource to `DELETE` it and return a `404`. However, the state on the server is the same after each `DELETE` call, but the response is different.

`GET`, `HEAD`, `OPTIONS` and `TRACE` methods are defined as safe, meaning they are only intended for retrieving data.  This makes them idempotent as well since multiple, identical requests will behave the same.

[:arrow_left: Resource Naming](Resource-Naming)
|
[HTTP Status Codes :arrow_right:](HTTP-Status-Codes)

---

[![Creative Commons License](http://i.creativecommons.org/l/by-sa/4.0/88x31.png)](http://creativecommons.org/licenses/by-sa/4.0/)
This work by [RestApiTutorial.com](http://www.restapitutorial.com/) is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).

---
