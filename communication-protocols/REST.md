# REST (REpresentational State Transfer)

REST is a software architectural style which defines constrains for organizing web systems.

## REST constrains (defines RESTfull services)

- Client–server architecture
- Statelessness
- Cacheability
- Layered system
- Code on demand (optional)
- Uniform interface

## Richardson Maturity Model

1. ### Level 0

    One url, one method

2. ### Level 1 - Resources

    Multiple urls (resources), one method

3. ### Level 2 - HTTP Verbs

    Multiple urls, multiple methods (HTTP Verbs, HTTP semantic methods)

4. ### Level 3 - Hypermedia Controls or HATEOAS (Hypertext As The Engine Of Application State)

    All from level 2, plus an ability API of self-documenting (GET requests can return a list of urls with possible actions)

## CRUD

There is a popular mapping of a general computer science operations (mostly applicable to databases) to HTTP methods.

| CRUD | HTTP Verb |
|---|---|
| CREATE | POST |
| REQUEST | GET |
| UPDATE | PUT |
| DELETE | DELETE |

In this set of method POST semantically differs from others in IETF specification, so we can meet an approach of usage PUT as CREATE too.

### Idempotent HTTP methods

OPTIONS, GET, HEAD, PUT, DELETE

### Safe HTTP methods

OPTIONS, GET, HEAD

Safe HTTP methods could be cashed (by browser, proxy, gateway server).

## Links

- [REST? Возьмите тупой JSON-RPC](https://habr.com/ru/post/441854/)
- [А ваша служба является RESTful? Все что необходимо/обязательно знать про веб службы и REST](https://habr.com/ru/post/319984/)
