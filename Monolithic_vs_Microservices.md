# Monolithic vs Microservices

*A system design guide: how each architecture works, what it costs you, and how to choose*

---

Every application has to be organized and deployed somehow. **Monolithic** and **microservices** are the two main ways of doing that: one ships the entire application as a single unit, the other splits it into small independent services that talk over the network. This document explains how each one works, the real trade-offs of both, how microservices communicate, and how to decide which one your project actually needs.

## <u>Section 1: Monolithic Architecture</u>

- The application works as **one piece of code**.
- Everything lives in the same codebase: the API, the frontend, the business logic, and the data access.
- Developed, deployed, and scaled as **one singular component**.
- This is the starting point of almost any new application, and most applications start here.

```
+----------+  +----------------+  +-------------+  +--------------+
| Frontend |  | Business Logic |  | Data Access |  | One Database |
+----------+  +----------------+  +-------------+  +--------------+
        One codebase, one deployable unit, one CI/CD pipeline
```

### <u>Section 1.1: Advantages of Monolithic</u>

- **Easy to develop and deploy:** one build, one artifact, one deployment.
- **Code in one place:** you don't have to check many repositories to follow a feature.
- **One CI/CD pipeline and one infrastructure:** far less setup and far less to maintain.
- **Easy to debug:** a bug produces a single stack trace from end to end. Multiple repositories means harder debugging.
- **No latency (negligible):** the parts of the application call each other as normal in-process function calls, not network requests, so there is nothing to time out or retry.
- **Simple data consistency:** one database means you can wrap changes in a normal transaction. Either everything is saved or nothing is, with no extra work.
- **Used for small applications:** when the codebase is small, all of the above stays true and the architecture stays out of your way.

### <u>Section 1.2: Disadvantages of Monolithic</u>

- **It tends to become really big** when working on large applications. Builds get slower, the codebase gets harder to learn, and new developers take longer to onboard.
- **Many features leads to much more testing, which leads to fewer releases:** every change means retesting and redeploying the entire application, even for a one-line fix.
- **Deployments are slow to switch over:** it takes time to move traffic from the blue API to the green one.
- **Difficult to scale:** if one part gets more traffic than the others, you still have to scale the whole application, either by spinning up more instances of it (horizontal scaling) or by beefing up the CPU/RAM of the server (vertical scaling). You end up paying to scale code that isn't even busy.
- **One bad component can take everything down:** since it is all one process, a memory leak or crash in a minor feature can bring down the entire application.
- **Tech stack lock-in:** the whole application is one language and framework, so you can't use a better-suited tool for one specific part.

#### Blue/Green Deployment in short

You run **two identical production environments**. **Blue** is the version currently serving users, and **Green** holds the new version. You deploy and test on Green, then switch all the traffic to it at once, and if something goes wrong you switch straight back to Blue. In a monolith this is slow and expensive, because Green has to be a full running duplicate of the entire application before you can switch anything over.

## <u>Section 2: Microservices Architecture</u>

- Take the monolithic application and **break it into smaller components**.
- Each component has a **single responsibility** and is usually in charge of a single business functionality.
- Each component can have its **own infrastructure and database**.
- Each microservice is **its own application**, with its own version, separate from the others.

```
+---------------+  +----------------+  +----------------+
| Auth Service  |  | Order Service  |  | Email Service  |
| own database  |  | own database   |  | own database   |
+---------------+  +----------------+  +----------------+
 Separate codebases, deployed and scaled independently, talking over the network
```

**Important:** a service owning its own data is the whole point. If two services read and write the same database tables, they are stuck being deployed and changed together, and you get a **distributed monolith**: all the complexity of microservices with none of the independence.

### <u>Section 2.1: Communication Between Microservices</u>

#### 1) APIs (synchronous)

- Each microservice has its own endpoints the others can call. Used when we need **synchronous** communication between our components, meaning the caller waits for the answer.
- Each microservice also has its own **health endpoint**, so we can ping it to check if it is still functional.
- It causes some **latency**, since every call is now a real network request that can be slow or fail.
- To speed the communication up we can use **gRPC** and compression.
- Because the caller waits, a slow service slows down everyone calling it, so calls should always have a **timeout** and a retry policy.

#### 2) Message Broker (asynchronous)

- Used when we need **asynchronous** communication between components. Example: sending an email. The service drops a message in the email queue, and the email microservice picks it up from that queue and sends it out.
- The sender doesn't wait for a reply, so it stays fast and is not affected if the consumer is slow.
- If the consumer is down, the messages simply wait in the queue instead of being lost, and the queue also absorbs traffic spikes.
- Common ones: **RabbitMQ**, **Kafka**, and **AWS SQS**.

#### 3) Service Mesh

- Handles all the communication, as well as the discoverability and reliability of the services.
- It is an infrastructure layer (like **Istio** or **Linkerd**) that runs a small proxy next to each service, so retries, timeouts, load balancing, and encryption between services are handled outside your application code.

#### 4) API Gateway

- A **single entry point** that outside clients call instead of calling each service directly.
- It routes each request to the right service and handles the shared work in one place, like authentication, rate limiting, and TLS, so every service doesn't have to repeat it.

### <u>Section 2.2: Advantages of Microservices over Monolithic</u>

- **Single responsibility,** which makes each service easier to understand and maintain.
- Some services are **rarely touched**, like an email service, since it doesn't really change once it works.
- When we change something we only **redeploy that component**, unlike the monolithic where the whole application needs redeployment.
- **More reliable:** one component going down doesn't mean the whole application is down. This holds as long as the callers handle failure properly with timeouts, retries, and circuit breakers. Without that, one failing service can still drag the others down with it.
- **Each team can pick its own tech stack,** since each language excels at something different.
- **Better scalability and lower cost:** if one microservice has more traffic than the others, we scale only that component instead of the entire application.
- **Easier continuous deployment:** small independent releases instead of one big risky one.

### <u>Section 2.3: Disadvantages of Microservices</u>

- **Difficult to run the application locally.** You either mock the other endpoints or spin up the services in Docker containers (usually with Docker Compose).
- **Hard to debug:** a single request now crosses several services and repositories. The fix is **distributed tracing**: attach a correlation ID to every request and follow it across services with a tool like Jaeger or Zipkin, backed by centralized logging.
- **Increases complexity:** multiple CI/CD pipelines and multiple infrastructures to set up and maintain.
- **You have to worry about the communication between the services:** the network can be slow or fail, so retries, timeouts, and versioning your APIs so a change doesn't break the callers all become your problem.
- **Harder data consistency:** with a database per service you can't wrap an action that spans two services in a single transaction. You work with eventual consistency instead, using patterns like sagas.
- **More operational overhead:** monitoring, alerting, and deployments now have to be handled for many services instead of one.

## <u>Section 3: Which One to Choose</u>

#### Choose Monolithic when:

- You don't have scaling problems that exist yet.
- You are just starting out the project.
- You want to get to market as quickly as possible.
- The team is small, so the coordination cost of many services would outweigh the benefits.

#### Choose Microservices when:

- You are hooking into an existing workflow and know there will be traffic on day one.
- You are already having traffic and scaling problems.
- Multiple teams need to build and release independently without blocking each other.

#### The middle ground: a modular monolith

You don't have to pick one extreme on day one. A **modular monolith** still ships as one deployable unit (keeping the simple deployment, debugging, and transactions), but the code is split into strict internal modules with clear boundaries. When one module later needs to scale on its own, it can be pulled out into a real microservice with far less pain. Starting monolithic and splitting off services only when a real problem appears is a normal, healthy path.

**At a glance:**

| | Monolithic | Microservices |
|---|---|---|
| **Codebase** | One repository holding everything | One repository per service |
| **Deployment** | The whole application ships at once | Each service ships on its own |
| **Scaling** | Scale the entire application, even for one busy part | Scale only the service under load |
| **Data** | One database, normal transactions | A database per service, eventual consistency |
| **A component fails** | The whole application usually goes down | Only that feature breaks, if callers handle failure |
| **Debugging** | One stack trace, easy to follow | A request crosses services, needs tracing |
| **Best for** | Small teams, new projects, unknown traffic | Multiple teams, known heavy traffic |

---

**Author & Copyright Notice**

This document was made by **Mohammad Ali Joumaa**.

© 2026 Mohammad Ali Joumaa. All rights reserved. This document is copyrighted and may not be used, copied, reproduced, or distributed in any form without the express permission of the author.
