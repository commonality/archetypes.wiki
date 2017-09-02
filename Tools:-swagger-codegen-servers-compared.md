![Business archetypes logo][logo-commonalaxy.png]

> [![REST APIs][icon-swagger-30-image] `swagger-codegen`][swagger-codegen-github-url] offers **backend (micro-)frameworks** to **serve your APIs**. Which ones are best per programming language?

## Table of contents

<!-- toc -->

- [1. Eleven languages with server stubs](#1-eleven-languages-with-server-stubs)
- [2. `Node.js`](#2-nodejs)
- [3. `PHP`](#3-php)
- [4. `Ruby`](#4-ruby)
- [5. Resources](#5-resources)

<!-- tocstop -->

<!-- tocend -->

## 1. Eleven languages with server stubs

[Swagger Codegen][swagger-codegen-github-url] offers **server stubs** for eleven programming languages.

1. **C#** (ASP.NET Core, NancyFx)
1. **C++** (Pistache, Restbed)
1. **Erlang**
1. **Go**
1. **Haskell**
1. **Java** (MSF4J, Spring, Undertow, JAX-RS: CDI, CXF, Inflector, RestEasy, Play Framework)
1. **PHP** (Lumen, Slim, Silex, [Symfony](https://symfony.com/), [Zend Expressive](https://github.com/zendframework/zend-expressive))
1. **Python** (Flask)
1. **NodeJS** (Connect)
1. **Ruby** (Sinatra, Rails 5)
1. **Scala** ([Finch](https://github.com/finagle/finch), Scalatra)

## 2. `Node.js`
> ![Tutorials][user-manual-image] Read the [**`Node.js`**](https://github.com/swagger-api/swagger-codegen/wiki/Server-stub-generator-HOWTO#nodejs) server-stub generation instructions.

Swagger Codegen offers one Node.js (`JavaScript`-based) micro-service framework: [Connect][nodejs-connect-url] from Sencha Labs

## 3. `PHP`
> ![Tutorials][user-manual-image] Read the [**`PHP Slim`**](https://github.com/swagger-api/swagger-codegen/wiki/Server-stub-generator-HOWTO#php-slim), [**`PHP Lumen`**](https://github.com/swagger-api/swagger-codegen/wiki/Server-stub-generator-HOWTO#php-lumen), and [**`PHP Silex`**](https://github.com/swagger-api/swagger-codegen/wiki/Server-stub-generator-HOWTO#php-silex) server-stub generation instructions.

Swagger Codgen generates three of the top PHP microframeworks ([as ranked by
Slant][slant-best-php-microframeworks-url]):


| Ranking | Recommendations                | Framework                  |
|--------:|--------------------------------|----------------------------|
| **2**   | <small>26 :+1:, 5 :-1:</small> | [Slim][php-slim-php-url]   |
| **3**   | <small>9 :+1:, 6 :-1:</small>  | [Lumen][php-lumen-url]     |
| **4**   | <small>8 :+1:, 2 :-1:</small>  | [Silex][php-silex-php-url] |


## 4. `Ruby`
> ![Tutorials][user-manual-image] Read the [**`Ruby on Rails 5`**](https://github.com/swagger-api/swagger-codegen/wiki/Server-stub-generator-HOWTO#ruby-on-rails-5) and [**`Sinatra`**](https://github.com/swagger-api/swagger-codegen/wiki/Server-stub-generator-HOWTO#ruby-sinatra) server-stub generation instructions.

Swagger Codegen offers the top two Ruby frameworks [per Slant's rankings][slant-ruby-top-frameworks-url]:

| Ranking | Recommendations               | Framework                  |
|--------:|-------------------------------|----------------------------|
| **1**   | <small>5 :+1:, 0 :-1:</small> | [Ruby on Rails 5][ruby-rails5-url]   |
| **2**   | <small>2 :+1:, 0 :-1:</small> | [Sinatra][ruby-sinatra-url]     |


## 5. Resources

[Server stub generator HOWTO][server-stub-generator-howto-url] gives instructions for generating a server stub.

[java-swagger-inflector-url]:  https://github.com/swagger-api/swagger-inflector
[java-undertow-url]:  https://github.com/undertow-io/undertow/
[nodejs-connect-url]: https://github.com/senchalabs/connect
[nodejs-logo-image]: ./img/nodejs-logo.png
[php-logo-image]: ./img/php-logo.png
[php-lumen-url]: https://lumen.laravel.com/
[php-silex-php-url]: https://silex.symfony.com/
[php-slim-php-url]: https://www.slimframework.com/
[php-symfony]: https://symfony.com/
[php-ze-ph-url]: http://zendframework.github.io/zend-expressive/
[rest-api-25-image]: ./img/icon-rest-api-25.png
[ruby-logo-image]: ./img/ruby-logo.png
[ruby-rails5-url]:  http://rubyonrails.org/
[ruby-sinatra-url]:  http://www.sinatrarb.com/
[scala-finch-url]:  https://github.com/finagle/finch
[scala-scalatra-url]:  http://scalatra.org/
[server-stub-generator-howto-url]:https://github.com/swagger-api/swagger-codegen/wiki/Server-stub-generator-HOWTO
[slant-best-php-microframeworks-url]: https://www.slant.co/topics/2642/~php-microframeworks
[slant-best-php-microframeworks-url]: https://www.slant.co/topics/2642/~php-microframeworks
[slant-php-framework-fat-free]: https://www.slant.co/topics/2642/viewpoints/2/~php-microframeworks~fat-free-framework
[slant-php-framework-lumen]: https://www.slant.co/topics/2642/viewpoints/7/~php-microframeworks~lumen
[slant-php-framework-open-limonade]: https://www.slant.co/topics/2642/viewpoints/6/~php-microframeworks~limonade
[slant-php-framework-open-mini-3]: https://www.slant.co/topics/2642/viewpoints/8/~php-microframeworks~mini-3
[slant-php-framework-open-qoob]: https://www.slant.co/topics/2642/viewpoints/5/~php-microframeworks~open-qoob
[slant-php-framework-open-siler]: https://www.slant.co/topics/2642/viewpoints/10/~php-microframeworks~siler
[slant-php-framework-open-yii]: https://www.slant.co/topics/2642/viewpoints/9/~php-microframeworks~yii
[slant-php-framework-silex]: https://www.slant.co/topics/2642/viewpoints/3/~php-microframeworks~silex
[slant-php-framework-slim]: https
[slant-ruby-top-frameworks-url]: https://www.slant.co/topics/5479/~ruby-web-frameworks
[slant-url]: https://www.slant.co/
[swagger-codegen-github-url]: https://github.com/swagger-api/swagger-codegen
[swagger-codegen-url]: https://swagger.io/swagger-codegen/
[user-manual-image]: ./img/user-manual-grey-50.png
[icon-rest-client-image]: ./img/icon-rest-client.png
[logo-commonalaxy.png]: ./img/logo-commonalaxy.png
[mda-book-url]: https://www.amazon.com/Enterprise-Patterns-MDA-Building-Archetype/dp/032111230X
[quote-left-image]: ./img/quote-left-25.png
[icon-rest-api-image]: ./img/icon-rest-api.png
[swagger-ui-party-url]: http://api.swindle.net/swagger-ui/#/
[icon-swagger-30-image]: ./img/icon-swagger-30.png
