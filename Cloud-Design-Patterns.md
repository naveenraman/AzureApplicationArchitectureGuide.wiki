# Table of Contents
[Table of Contents]: #table-of-contents
# [Cloud Design Patterns]
- [Categories]
  - [Availability]
  - [Data Management]
  - [Design and Implementation]
  - [Messaging]
  - [Management and Monitoring]
  - [Performance and Scalability]
  - [Resiliency]
  - [Security]
- [Catalog of patterns]

# Cloud Design Patterns
[Cloud Design Patterns]: #cloud-design-patterns

## Categories
[Categories]: #categories

### Availability
[Availability]: #availability

| Pattern | Summary |
| ----------- | ----------- |
| Deployment Stamps | Deploy multiple independent copies of application components, including data stores |
| Geodes | Deploy backend services into a set of geographical nodes, each of which can service any client request in any region |
| Health Endpoint Monitoring | Implement functional checks in an application that external tools can access through exposed endpoints at regular intervals |
| Queue-Based Load Leveling | Use a queue that acts as a buffer between a task and a service that it invokes, to smooth intermittent heavy loads |
| Throttling | Control the consumption of resources by an instance of an application, an individual tenant, or an entire service|

### Data Management
[Data Management]: #data-management

| Pattern | Summary |
| ----------- | ----------- |
| Cache-Aside | Load data on demand into a cache from a data store |
| CQRS | Segregate operations that read data from operations that update data by using separate interfaces |
| Event Sourcing | Use an append-only store to record the full series of events that describe actions taken on data in a domain |
| Index Table | Create indexes over the fields in data stores that are frequently referenced by queries |
| Materialized View | Generate pre populated views over the data in one or more data stores when the data isn't ideally formatted for required query operations |
| Sharding | Divide a data store into a set of horizontal partitions or shards |
| Static Content Hosting | Deploy static content to a cloud-based storage service that can deliver them directly to the client |
| Valet Key | Use a token or key that provides clients with restricted direct access to a specific resource or service |

### Design and Implementation
[Design and Implementation]: #design-and-implementation

| Pattern | Summary |
| ----------- | ----------- |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |


### Messaging
[Messaging]: #messaging

| Pattern | Summary |
| ----------- | ----------- |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |


### Management and Monitoring
[Management and Monitoring]: #management-and-monitoring

| Pattern | Summary |
| ----------- | ----------- |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |

### Performance and Scalability
[Performance and Scalability]: #performance-and-scalability

| Pattern | Summary |
| ----------- | ----------- |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |

### Resiliency
[Resiliency]: #resiliency

| Pattern | Summary |
| ----------- | ----------- |
| | |
| | |
| | |
| | |
| | |
| | |
| | |
| | |


### Security
[Security]: #security

| Pattern | Summary |
| ----------- | ----------- |
| | |
| | |
| | |

## Catalog of patterns
[Catalog of patterns]: #catalog-of-patterns

| Pattern | Summary | Category |
| ----------- | ----------- | ----------- |
| Ambassador | Create helper services that send network requests on behalf of a consumer service or application | Design and Implementation, Management and Monitoring |
| Anti-Corruption Layer | Implement a façade or adapter layer between a modern application and a legacy system | Design and Implementation, Management and Monitoring |
| Asynchronous Request-Reply | Decouple backend processing from a frontend host, where backend processing needs to be asynchronous, but the frontend still needs a clear response | Messaging |
| Backends for Frontends | Create separate backend services to be consumed by specific frontend applications or interfaces | Design and Implementation |
| Bulkhead | Isolate elements of an application into pools so that if one fails, the others will continue to function | Resiliency |
| Cache-Aside | Load data on demand into a cache from a data store | Data Management, Performance and Scalability|
| Choreography | Let each service decide when and how a business operation is processed, instead of depending on a central orchestrator | Messaging, Performance and Scalability |
| Circuit Breaker | Handle faults that might take a variable amount of time to fix when connecting to a remote service or resource | Resiliency |
| Claim Check | Split a large message into a claim check and a payload to avoid overwhelming a message bus | Messaging |
| Compensating Transaction | Undo the work performed by a series of steps, which together define an eventually consistent operation | Resiliency |
| Competing Consumers | Enable multiple concurrent consumers to process messages received on the same messaging channel | Messaging |
| Compute Resource Consolidation | Consolidate multiple tasks or operations into a single computational unit | Design and Implementation |
| CQRS | Segregate operations that read data from operations that update data by using separate interfaces | Data Management, Design and Implementation, Performance and Scalability |
| Deployment Stamps | Deploy multiple independent copies of application components, including data stores | Availability, Performance and Scalability |
| Event Sourcing | Use an append-only store to record the full series of events that describe actions taken on data in a domain | Data Management, Performance and Scalability|
| External Configuration Store | Move configuration information out of the application deployment package to a centralized location | Design and Implementation, Management and Monitoring |
| Federated Identity | Delegate authentication to an external identity provider | Security |
| Gatekeeper | Protect applications and services by using a dedicated host instance that acts as a broker between clients and the application or service, validates and sanitizes requests, and passes requests and data between them | Security |
| Gateway Aggregation | Use a gateway to aggregate multiple individual requests into a single request | Design and Implementation, Management and Monitoring |
| Gateway Offloading | Offload shared or specialized service functionality to a gateway proxy | Design and Implementation, Management and Monitoring |
| Gateway Routing | Route requests to multiple services using a single endpoint | Design and Implementation, Management and Monitoring |
| Geodes | Deploy backend services into a set of geographical nodes, each of which can service any client request in any region | Availability, Performance and Scalability |
| Health Endpoint Monitoring | Implement functional checks in an application that external tools can access through exposed endpoints at regular intervals | Availability, Management and Monitoring, Resiliency |
| Index Table | Create indexes over the fields in data stores that are frequently referenced by queries | Data Management, Performance and Scalability |
| Leader Election | Coordinate the actions performed by a collection of collaborating task instances in a distributed application by electing one instance as the leader that assumes responsibility for managing the other instances | Design and Implementation, Resiliency |
| Materialized View | Generate pre populated views over the data in one or more data stores when the data isn't ideally formatted for required query operations | Data Management, Performance and Scalability |
| Pipes and Filters | Break down a task that performs complex processing into a series of separate elements that can be reused | Design and Implementation, Messaging |
| Priority Queue | Prioritize requests sent to services so that requests with a higher priority are received and processed more quickly than those with a lower priority | Messaging, Performance and Scalability |
| Publisher/Subscriber | Enable an application to announce events to multiple interested consumers asynchronously, without coupling the senders to the receivers | Messaging |
| Queue-Based Load Leveling | Use a queue that acts as a buffer between a task and a service that it invokes in order to smooth intermittent heavy loads | Availability, Messaging, Resiliency, Performance and Scalability |
| Retry | Enable an application to handle anticipated, temporary failures when it tries to connect to a service or network resource by transparently retrying an operation that's previously failed | Resiliency |
| Scheduler Agent Supervisor | Coordinate a set of actions across a distributed set of services and other remote resources | Messaging, Resiliency |
| Sequential Convoy | Process a set of related messages in a defined order, without blocking processing of other groups of messages | Messaging |
| Sharding | Divide a data store into a set of horizontal partitions or shards | Data Management, Performance and Scalability |
| Sidecar | Deploy components of an application into a separate process or container to provide isolation and encapsulation | Design and Implementation, Management and Monitoring |
| Static Content Hosting | Deploy static content to a cloud-based storage service that can deliver them directly to the client | Design and Implementation, Data Management, Performance and Scalability |
| Strangler | Incrementally migrate a legacy system by gradually replacing specific pieces of functionality with new applications and services | Design and Implementation, Management and Monitoring |
| Throttling | Control the consumption of resources used by an instance of an application, an individual tenant, or an entire service | Availability, Performance and Scalability |
| Valet Key | Use a token or key that provides clients with restricted direct access to a specific resource or service | Data Management, Security |