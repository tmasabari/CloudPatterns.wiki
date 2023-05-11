1. [API Gateways](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)
* In a microservices architecture, a client might interact with more than one front-end service. 
* Given this fact, how does a client know what endpoints to call? 
* * What happens when new services are introduced, or existing services are refactored? 
* * How do services handle SSL termination, authentication, and other concerns? An API gateway can help to address these challenges.

What is an API gateway?
* An API gateway sits between clients and services. 
* It acts as a reverse proxy, routing requests from clients to services. 
* It may also perform various cross-cutting tasks such as authentication, SSL termination, and rate limiting. 
![image](https://github.com/tmasabari/CloudPatterns/assets/3268355/c48d2e4b-77ff-4016-965f-7d768a5b6da9)

There are some potential problems with exposing services directly to clients:

* It can result in complex client code. The client must keep track of multiple endpoints, and handle failures in a resilient way.
* It creates coupling between the client and the backend. The client needs to know how the individual services are decomposed. That makes it harder to maintain the client and also harder to refactor services.
* A single operation might require calls to multiple services. That can result in multiple network round trips between the client and the server, adding significant latency.
* Each public-facing service must handle concerns such as authentication, SSL, and client rate limiting.
* Services must expose a client-friendly protocol such as HTTP or WebSocket. This limits the choice of [communication protocols](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication).
* Services with public endpoints are a potential attack surface, and must be hardened.

## API Management 
API Management is a turnkey solution for publishing APIs to **external and internal** customers. It provides features that are useful for managing a public-facing API, including rate limiting, IP restrictions, and authentication using Azure Active Directory or other identity providers. API Management doesn't perform any load balancing, so it should be used in conjunction with a load balancer such as Application Gateway or a reverse proxy. For information about using API Management with Application Gateway, see [Integrate API Management in an internal VNet with Application Gateway](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-integrate-internal-vnet-appgateway).

## Considerations
* The gateway is a potential bottleneck or single point of failure in the system, so always deploy at least two replicas for high availability. You may need to scale out the replicas further, depending on the load.
* Also consider running the gateway on a dedicated set of nodes in the cluster. Benefits to this approach include:
  - Isolation. All inbound traffic goes to a fixed set of nodes, which can be isolated from backend services.
  - Stable configuration. If the gateway is misconfigured, the entire application may become unavailable.
  - Performance. You may want to use a specific VM configuration for the gateway for performance reasons.
