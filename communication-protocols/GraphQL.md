# GraphQL

## Main traits

- It's database agnostic.
- It's transport agnostic.
- It's a client-server RPC-like architecture:
  - On a sever we define a function and specify in our client a request pointing to this function and providing its input. In a response we get its output.
  - The main difference with RPC is a capability of invoking several nesting functions per one request. So in one roundtrip we can receive data we usually should make several requests for.
- It's strongly typed. Works with statical analyzers. Compatible with TypeScript.

## Known problems

- **Authorization**. Not implemented from the box. It's not evident how to implement it properly.
- **N+1 problem**. With nesting requests may affect performance getting information by separate requests to the DB. To overcome it you may use **DataLoader** utility. DataLoader batchs requests and cache the results.
- **API complexity**. Bad GraphQL API is much worse than a bad REST API. It's a great effort to built a good one.

## Components of a GraphQL web service

1. Network transport system. The most often (and best provided with tools) it's an HTTPS.
2. Network server. Mostly it's an HTTP server and the most common is Express (e.g., Apollo Server uses it).
3. GraphQL server. All customs servers are built over original GraphQL.js Server. Example: Apollo Server.
4. GraphQL client. You may not use any of client and send all the queries and mutations by hand but it's a pain. The most known and rich with features clients are Relay and Apollo Client.

## Terms

- **Types** - the way GraphQL describes any entities as objects in its own Type language. It gives as: scalar, enumeration, lists, union and input types, interfaces. And two special types: Query and Mutation types.
- **Queries** - messages from a client to a server to ask information. Client specifies fields it wants, their hierarchy and values. For example: `query {  stuff {    eggs    shirt    pizza  }}`.
- **Mutations** - another type of messages from client to a server. Unlike queries they aren't for asking of information but for making changes, mutations (in a DB, cache or anywhere).
- **Resolvers** - they are functions matching fields described in a query with some place and a way to get them (e.g., make an SQL request to a DB). Or the same way deal with mutations received from a client.
- **Schema** - the schema links all types and resolvers together documenting for both developers and GraphQL packages your API.

## Good client features

- Dealing with a network (handling requests)
- Storing data and access them
- Normalizing data keeping in a store (for deduplication and atomic usage)
- Pub/sub mechanism for synchronization data between store and interface components
- Immediate applying changes to an interface with restoring previous when failed
- Generating and validating types
