![Business archetypes logo][business-archetypes-logo-image]

## Table of contents ⍟ <small> `commonality/archetypes`</small>

<!-- toc -->

- [1. Business context and purpose](#1-business-context-and-purpose)
- [2. Model-driven OpenAPIs](#2-model-driven-openapis)
- [3. API microservices](#3-api-microservices)
  * [3.1. Generating microservice stubs](#31-generating-microservice-stubs)
  * [3.2. Documenting microservices](#32-documenting-microservices)
- [4. API client SDKs](#4-icon-rest-client-sdks)
  * [4.1. Generating SDKs](#41-generating-sdks)
  * [4.1. Documenting SDKs](#41-documenting-sdks)
- [5. Organization of `archetypes` documents](#5-organization-of-archetypes-documents)

<!-- tocstop -->

<!-- tocend -->

## 1. Business context and purpose
> ![Quote][quote-left-image] A __business archetype__ is a primordial thing that occurs consistently and universally in business domains and business software systems.
>
> Arlow & Neustadt, [_Enterprise patterns and MDA: building better software with archetype patterns and UML_][mda-book-url], 2006, p. 5




## 2. Model-driven OpenAPIs

`archetypes` establish an open, vendor-neutral approach to software development. `archetypes` define __business archetypes__ expressed as __models__ in structured specifications called __OpenAPI/Swagger Specs__. OpenAPI/Swagger Specs benefit business software by providing:

1. __A common vocabulary and operating framework__ for how `People` and `Organizations` engage in `Orders`, as well as managing these relationships as `Customers` (CRM).
2. __Executable documentation__ that articulates these models and how they interact.
3. __Open-source tools that automatically generate microservice "stubs" and client SDKs__.


## 3. API microservices
> ![Quote][quote-left-image] Microservices is an approach to application development in which a large application is built as a suite of modular services. Each module supports a specific business goal and uses a simple, well-defined interface to communicate with other sets of services.
>
> What is microservices? - Definition from WhatIs.com. (n.d.). Retrieved August 29, 2017, from http://searchmicroservices.techtarget.com/definition/microservices

![API microservices][icon-rest-api-image]
_When you see this image, microservice API information will follow._

### 3.1. Generating microservice stubs

Open-source tools like `swagger-codegen` generate microservice stubs based on OpenAPI/Swagger Specs.

### 3.2. Documenting microservices

Swagger-UIs consume OpenAPI/Swagger Specs and present business archetype models.

_Try it:_
> [View the `Party` archetype pattern][swagger-ui-party-url] in Swagger-UI.



## 4. API client SDKs
> When you see the "API SDKs" image in the `archetypes` documentation, it means you're viewing information about __API client SDKs__ that consume Web services.

![API SDKs][icon-rest-client-image] _When you see this image, API client SDK information will follow._

### 4.1. Generating SDKs

### 4.1. Documenting SDKs


## 5. Organization of `archetypes` documents

Document titles are prefixed by __type__:

 * __API__: microservice and business model documentation
 * __SDK__: client software that consume microservices
 * __Tools__: development resources for Business Archetypes

Select a topic in the __Pages__ menu on the left side of every page to learn more about the design, production, and consumption of Business Archetypes.

[business-archetypes-logo-image]: ./img/logo-commonalaxy.png
[icon-rest-api-image]: ./img/icon-rest-api.png
[icon-rest-client-image]: ./img/icon-rest-client.png
[logo-commonalaxy.png]: http://swindle.net/media/images/logo-commonalaxy.png
[mda-book-url]: https://www.amazon.com/Enterprise-Patterns-MDA-Building-Archetype/dp/032111230X
[quote-left-image]: ./img/quote-left-25.png
[swagger-ui-party-url]: http://api.swindle.net/swagger-ui/#/
[wiki-home-url]: ./Home
