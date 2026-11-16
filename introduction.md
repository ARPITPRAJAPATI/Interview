# Day 1 – Resume-Based Interview Preparation
## Backend Engineering Fundamentals

**Candidate:** Arpit Kumar Prajapati  
**Target Role:** Backend Developer / Software Engineer

---

# 1. Tell Me About Yourself

### Interview-Ready Introduction

Thank you for giving me this opportunity to introduce myself.

My name is Arpit Kumar Prajapati. I am currently pursuing my B.Tech in Computer Science and Engineering from KIET Group of Institutions, Ghaziabad. I completed my schooling from SSMV School, Shahjahanpur.

I have a strong interest in backend engineering because I enjoy understanding how applications work behind the scenes, from designing APIs and managing databases to implementing business logic and building reliable systems.

During my learning journey, I have worked with technologies such as Node.js, Express.js, MongoDB and PostgreSQL. I have also explored cloud-native technologies and DevOps practices, including AWS, Docker, Kubernetes, Jenkins and Terraform.

I gained practical industry exposure through my Backend Development Internship at Vibrant IT Solutions, where I worked on banking application backend logic and data flow, along with gaining exposure to cloud integration and deployment workflows.

Apart from my technical experience, I am also involved in product development and entrepreneurship. I am the Co-Founder of Calotes, a vintage and thrift e-commerce brand, where I contributed to developing its e-commerce website. I am also the Founder of JobsOnly, a campus-focused career and student talent platform, where I lead a team of four members and work on backend architecture and system design.

Beyond technology, I serve as the Vice President of KIET Fashion Society, where I have developed leadership, team coordination and organizational skills.

I believe this combination of technical knowledge, practical exposure and leadership experience makes me adaptable, eager to learn and ready to contribute to a software engineering team.

### Speaking Improvements

| Avoid Saying | Better Expression |
|---|---|
| I have a great inclination towards | I have a strong interest in |
| That's why I indulged myself into this | This motivated me to pursue this field |
| I learned multiple things | I gained experience in several areas |
| Creating APIs and connecting APIs | Designing APIs and integrating them with databases |
| How banking works | Banking application workflows and business logic |
| Hands-on experience on | Hands-on experience with |
| Extracurricular abilities | Leadership and extracurricular experience |

---

# 2. Backend Engineering Fundamentals

## Q1. What is Backend Development?

### Concept

Backend development refers to building and maintaining the server-side components of an application.

It involves:

- Handling business logic
- Processing client requests
- Managing databases
- Implementing authentication and authorization
- Communicating with external services
- Handling errors and application security

A typical application has three major components:

1. **Frontend:** The user interface that users interact with.
2. **Backend:** Handles application logic and processes requests.
3. **Database:** Stores and manages application data.

### Practical Example: Banking Application Login

1. User enters an email and password on the frontend.
2. Frontend sends login credentials to the backend through an API.
3. Backend validates the request.
4. Backend checks the user information in the database.
5. Backend verifies the password.
6. Backend generates an authentication token or session.
7. Backend sends a response to the frontend.
8. Frontend displays the dashboard.

### Interview-Ready Answer

Backend development refers to building and maintaining the server-side components of an application.

It involves handling business logic, processing client requests, managing databases, implementing authentication and authorization, and communicating with external services.

For example, in a banking application, when a user performs a transaction, the backend validates the request, verifies the user's balance, processes the transaction and updates the database.

The frontend is responsible for the user interface, whereas the backend handles the underlying application logic and data processing.

My interest in backend development comes from understanding how these components work together to build reliable and scalable applications.

### Possible Follow-Up Questions

**Q. What are the main responsibilities of a backend developer?**

- API development
- Business logic implementation
- Database management
- Authentication and authorization
- Error handling
- Security
- Performance optimization
- Integration with external services

**Q. Can an application work without a backend?**

Yes. A static website can work without a backend. Some applications can also use services such as Firebase for backend functionality. However, applications requiring custom business logic, centralized data management or complex processing generally need backend services.

---

## Q2. Why Did You Choose Backend Development?

### Concept

Connect your personal interest with your technical journey.

Your reasoning can include:

- You enjoy understanding how applications work internally.
- You like developing APIs and implementing business logic.
- You enjoy database design and data management.
- You are interested in system architecture and scalability.

### Interview-Ready Answer

I chose backend development because I am particularly interested in understanding how applications work behind the scenes.

I enjoy working with server-side logic, designing APIs, managing databases and understanding how different components communicate with each other.

While exploring backend development, I became interested in topics such as database management, system architecture, authentication and application scalability.

Working on projects like KubePay further strengthened my interest because I got to explore practical concepts such as transaction management, idempotency, security and cloud deployment.

That's why I decided to focus on backend engineering and continuously improve my understanding of building reliable software systems.

### Possible Follow-Up Questions

**Q. Why not frontend development?**

I appreciate frontend development as an important part of software engineering, but I find server-side logic, data management and system architecture more interesting. That's where I want to build my expertise.

**Q. What do you enjoy most about backend development?**

I particularly enjoy designing the logic behind application functionality and understanding how data flows between APIs, servers and databases.

**Q. What is the most interesting backend problem you have explored?**

You can discuss KubePay's transaction consistency and idempotency mechanisms, provided you can explain their actual implementation.

---

## Q3. What Happens Behind the Scenes When a User Visits a Website?

### Step 1: User Enters a URL

For example:

`https://example.com`

The browser needs to find the server hosting that website.

### Step 2: DNS Resolution

DNS stands for Domain Name System.

It translates a domain name into an IP address.

Example:

`example.com → 93.184.216.34`

### Step 3: Establishing a Connection

The browser establishes a connection with the server.

- TCP establishes reliable communication.
- TLS provides encryption for HTTPS.
- HTTP defines how requests and responses are exchanged.

For HTTP/3, QUIC is used instead of TCP.

### Step 4: Sending an HTTP Request

The browser sends an HTTP request to the server.

```http
GET /products HTTP/1.1
Host: example.com
```

### Step 5: Backend Processes the Request

The backend receives the request and performs operations such as:

- Routing
- Authentication
- Input validation
- Business logic
- Database queries

### Step 6: Database Interaction

The backend communicates with the database if the requested operation requires data.

```sql
SELECT * FROM products;
```

### Step 7: Server Sends a Response

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Response body:

```json
{
  "products": [
    {
      "id": 1,
      "name": "Laptop"
    }
  ]
}
```

### Step 8: Browser Renders the Result

The browser processes the response and displays the website or updates the page.

### Interview-Ready Answer

When a user visits a website, several processes happen behind the scenes.

First, the browser performs DNS resolution to convert the domain name into an IP address.

Next, it establishes a connection with the server using TCP and TLS for HTTPS communication.

After establishing the connection, the browser sends an HTTP request to the server.

The backend receives the request, processes it through the appropriate route and business logic, and communicates with the database if required.

Once the processing is complete, the server sends an HTTP response containing the requested data or content.

Finally, the browser processes that response and renders the website for the user.

This complete process involves communication between the client, server and database.

### Possible Follow-Up Questions

| Question | Key Answer |
|---|---|
| What is DNS? | Domain Name System |
| What is an IP address? | Network address identifying a device/interface |
| What is HTTP? | Application-layer communication protocol |
| What is HTTPS? | HTTP secured using TLS |
| What is TCP? | Reliable, connection-oriented transport protocol |
| What is TLS? | Protocol providing communication security |
| What is an HTTP status code? | Indicates the result of an HTTP request |
| Request vs Response? | Client message vs server reply |

---

## Q4. What is an API?

### Concept

API stands for Application Programming Interface.

An API is a defined interface that allows two software components to communicate with each other through agreed rules and formats.

In backend development, APIs allow frontend applications, mobile applications and external services to interact with backend functionality.

### Practical Example: Banking Application

The frontend wants to retrieve a user's account balance.

It sends a request:

```http
GET /api/accounts/balance
```

The backend processes the request, retrieves the balance and returns:

```json
{
  "accountNumber": "XXXX1234",
  "balance": 25000
}
```

The frontend displays the balance.

### Important API Components

- **Endpoint:** The URL where an API resource can be accessed.
- **HTTP Method:** Defines the operation.
- **Headers:** Carry metadata.
- **Request Body:** Contains data sent by the client.
- **Response:** Contains the server's result.
- **Status Code:** Indicates the request outcome.

### Common HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get user |
| POST | Create/process | Create account |
| PUT | Replace resource | Update full profile |
| PATCH | Partially update | Update email |
| DELETE | Delete resource | Delete account |

### Interview-Ready Answer

API stands for Application Programming Interface.

It acts as an interface that allows different software components to communicate with each other through predefined rules and protocols.

In backend development, APIs are commonly used to enable communication between frontend applications and backend services.

For example, when a user wants to check their bank balance, the frontend sends an API request to the backend. The backend processes the request, retrieves the required information from the database and returns the response, usually in JSON format.

APIs help separate frontend and backend responsibilities and allow different applications and services to communicate efficiently.

### Possible Follow-Up Questions

1. What is an API endpoint?
2. What is JSON?
3. What is the difference between GET and POST?
4. What are HTTP status codes?
5. What is API authentication?
6. What is API authorization?
7. What is API versioning?
8. What is API rate limiting?
9. What is an API gateway?

---

## Q5. What is REST Architecture?

### Concept

REST stands for Representational State Transfer.

It is an architectural style used to design network-based applications, particularly web APIs.

REST APIs organize application functionality around resources identified through URLs or endpoints.

### Practical Example

In a student management system:

- `/students` represents a collection of students.
- `/students/101` represents a specific student.
- `GET /students` retrieves students.
- `POST /students` creates a student.
- `GET /students/101` retrieves student 101.
- `DELETE /students/101` deletes student 101.

### Six REST Architectural Constraints

**1. Client-Server**

Client and server have separate responsibilities.

Frontend handles the user interface, while the backend handles business logic and data.

**2. Statelessness**

Each request must contain the information needed to process it. The server does not depend on stored client session state between requests.

For example, an authenticated API request may carry a JWT in its Authorization header.

**3. Cacheability**

Responses should indicate whether they can be cached.

For example, frequently requested public product information may be cached.

**4. Uniform Interface**

Communication follows a consistent interface, including resource identification and standard HTTP methods.

**5. Layered System**

The client doesn't necessarily know whether it is communicating directly with the application server or through intermediate components such as proxies, gateways or load balancers.

**6. Code on Demand (Optional)**

The server can optionally provide executable code to the client, such as JavaScript.

### Interview-Ready Answer

REST stands for Representational State Transfer. It is an architectural style used to design APIs that communicate over a network.

REST APIs organize application functionality around resources, which are identified through URLs or endpoints.

They commonly use HTTP methods such as GET, POST, PUT, PATCH and DELETE to perform operations on those resources.

One of the most important principles of REST is statelessness, which means every request should contain the information required by the server to process it.

REST also follows other constraints, such as client-server separation, cacheability, a uniform interface and layered architecture.

These principles help create APIs that are consistent, maintainable and scalable.

### Possible Follow-Up Questions

| Question | Key Answer |
|---|---|
| REST vs RESTful? | REST is the architectural style; RESTful describes an API following its principles |
| Is REST a protocol? | No, it is an architectural style |
| What is statelessness? | Each request carries the required context |
| Can REST use XML? | Yes, REST is not restricted to JSON |
| What is resource-based routing? | Routes represent resources |
| What is idempotency? | Repeating an operation produces the same intended effect |
| Is POST idempotent? | Generally no |
| Are GET and PUT idempotent? | Yes, by HTTP semantics |

**Important:** REST APIs are not automatically scalable just because they are RESTful. Scalability also depends on application architecture, database design, caching and infrastructure.

---

## Q6. How Does a Backend Communicate With a Database?

### Concept

The backend communicates with a database through database drivers, client libraries or ORM tools.

Examples from the technologies you have worked with:

- MongoDB with Mongoose.
- PostgreSQL with Prisma.

### Complete Flow

Suppose a user wants to retrieve their profile.

**Step 1: Client sends a request**

```http
GET /api/users/101
```

**Step 2: Express receives the request**

```javascript
app.get("/api/users/:id", async (req, res) => {
    // Handle request
});
```

**Step 3: Backend validates the request**

It checks whether the user is authenticated and authorized to access the requested information.

**Step 4: Backend communicates with the database**

Using Prisma:

```javascript
const user = await prisma.user.findUnique({
    where: {
        id: 101
    }
});
```

Prisma translates the operation into a database query.

**Step 5: Database processes the query**

PostgreSQL searches for the matching record and returns the result.

**Step 6: Backend sends the response**

```javascript
res.status(200).json({
    success: true,
    data: user
});
```

### What is an ORM?

ORM stands for Object Relational Mapping.

It allows developers to interact with relational databases using programming-language objects and methods rather than manually writing every SQL query.

Examples:

- Prisma
- Sequelize
- TypeORM

Mongoose is an ODM (Object Data Modeling) library for MongoDB rather than a traditional relational ORM.

### Database Connection Pooling

Opening a new database connection for every request can create unnecessary overhead.

Connection pooling maintains a reusable set of database connections.

When a request needs the database:

1. Backend requests a connection from the pool.
2. The query is executed.
3. Results are returned.
4. The connection is released back into the pool.

This helps manage database resources efficiently.

### Interview-Ready Answer

A backend communicates with a database through database drivers, client libraries or ORM tools.

When a client sends a request, the backend first processes and validates it. After executing the required business logic, it interacts with the database to retrieve, insert, update or delete information.

For example, in a Node.js application using PostgreSQL, we can use Prisma as an ORM to perform database operations.

Prisma translates our application-level operations into database queries, which are executed by PostgreSQL. The database returns the result to the backend, and the backend sends an appropriate HTTP response to the client.

We can also use connection pooling to reuse database connections and manage resources efficiently.

### Possible Follow-Up Questions

1. What is an ORM?
2. What is Prisma?
3. What is Mongoose?
4. What is a database driver?
5. What is connection pooling?
6. What is a database transaction?
7. What is SQL injection?
8. What is a prepared statement?
9. What is indexing?
10. Why should the backend not expose direct database access to the frontend?

---

## Q7. What Is the Difference Between a Backend Developer and a Backend Engineer?

### Concept

Both roles can overlap significantly. The difference is generally in scope and engineering responsibility, not a strict industry-wide definition.

A backend developer typically focuses on implementing server-side functionality.

A backend engineer may additionally take broader responsibility for system architecture, scalability, reliability, performance, security and long-term maintainability.

### Comparison

| Backend Developer | Backend Engineer |
|---|---|
| Implements APIs | Designs backend architecture |
| Writes business logic | Considers system-wide design |
| Integrates databases | Optimizes data architecture |
| Fixes bugs | Investigates systemic failures |
| Implements features | Considers scalability and reliability |
| Focuses on assigned functionality | May own broader system components |

### Practical Example: Banking Application

A backend developer might implement:

- Login API
- Balance inquiry API
- Transaction history API

A backend engineer might additionally consider:

- How transaction consistency is maintained.
- How duplicate transactions are prevented.
- How services handle failures.
- How the system scales under heavy traffic.
- How authentication and authorization are designed.

These responsibilities overlap, especially in smaller engineering teams.

### Interview-Ready Answer

A backend developer primarily focuses on implementing server-side functionality, such as developing APIs, writing business logic and integrating databases.

A backend engineer generally takes a broader engineering approach by considering not only implementation but also system architecture, scalability, reliability, security and performance.

For example, while developing a banking application, implementing a transaction API is a backend development task. Designing mechanisms to maintain transaction consistency, prevent duplicate processing and handle failures involves broader backend engineering considerations.

However, both roles overlap, and the actual responsibilities depend on the organization and team structure.

### Possible Follow-Up Questions

- What is system architecture?
- What is scalability?
- What is high availability?
- What is fault tolerance?
- What is performance optimization?
- What is technical debt?
- What is distributed system design?

---

## Q8. What Makes a Backend System Scalable and Reliable?

### Understand the Two Terms

**Scalability**

The ability of a system to handle increasing workloads by adding or utilizing resources effectively.

For example, an application that handles 100 users today should have an approach to support 10,000 users as demand increases.

**Reliability**

The ability of a system to perform its intended functions correctly and consistently over time, including when failures occur.

For example, a banking application should not lose or duplicate transactions when a request is retried or a service fails.

### What Makes a System Scalable?

**1. Horizontal Scaling**

Adding more application server instances to distribute workload.

For example, running three backend instances instead of one.

**2. Vertical Scaling**

Increasing the resources of an existing machine, such as CPU or RAM.

**3. Load Balancing**

Distributing incoming requests across multiple backend instances.

**4. Caching**

Storing frequently accessed data temporarily to reduce repeated database queries.

Example: Redis.

**5. Database Optimization**

- Proper indexing
- Efficient queries
- Connection pooling
- Database read replicas where appropriate

**6. Asynchronous Processing**

Moving time-consuming tasks into background jobs or queues.

Example: Sending emails through a message queue instead of delaying the main API response.

### What Makes a System Reliable?

**1. Error Handling**

The application should handle unexpected errors gracefully.

**2. Database Transactions**

Transactions help ensure that related database operations follow ACID properties.

**3. Idempotency**

Prevents unintended duplicate effects when requests are retried.

This is particularly important in payment and banking applications.

**4. Monitoring and Logging**

Monitoring tools such as Prometheus and Grafana help track system health and performance.

**5. Health Checks and Recovery**

Systems should detect unhealthy instances and recover or replace them when possible.

**6. Security**

Authentication, authorization, input validation and secure communication protect system integrity.

### Interview-Ready Answer

A scalable and reliable backend system requires proper architecture, efficient resource management and fault-handling mechanisms.

Scalability means the system can handle increasing workloads without significant performance degradation. We can achieve this through horizontal scaling, load balancing, caching, database optimization and asynchronous processing.

Reliability means the system consistently performs its intended functions, even when unexpected failures occur.

For reliability, we need proper error handling, database transactions, idempotency, monitoring, logging and recovery mechanisms.

For example, in a banking application, idempotency helps prevent duplicate transaction processing during request retries, while database transactions help maintain data consistency.

Similarly, monitoring tools such as Prometheus and Grafana help identify performance issues and system failures.

Together, these practices help build backend systems that are scalable, reliable and maintainable.

### Possible Follow-Up Questions

| Question | Key Concept |
|---|---|
| What is horizontal scaling? | Adding more instances |
| What is vertical scaling? | Increasing resources of one machine |
| What is a load balancer? | Distributes traffic |
| What is caching? | Temporary data storage |
| What is Redis? | In-memory data store |
| What is fault tolerance? | Ability to continue despite failures |
| What is high availability? | Minimizing service downtime |
| What is idempotency? | Repeated requests do not cause unintended repeated effects |
| What are ACID properties? | Atomicity, Consistency, Isolation, Durability |
| What is monitoring? | Observing system health and performance |

---

# 3. Additional Technical Questions

## Q9. How Does Node.js Handle Concurrent Requests?

### Concept

Node.js uses a single-threaded, event-driven architecture and non-blocking I/O.

Important components:

- **Single-threaded JavaScript execution:** JavaScript code generally runs on one main thread.
- **Event Loop:** Coordinates the execution of callbacks and asynchronous operations.
- **Non-blocking I/O:** Allows Node.js to handle other work while waiting for operations like database queries or file reading.
- **libuv:** Provides the event loop and manages asynchronous operations, including a thread pool for certain tasks.

### Example

Imagine three users send requests:

1. User A requests data from MongoDB.
2. User B requests a user profile.
3. User C requests a file.

While User A's database operation is waiting for I/O, Node.js does not need to keep the JavaScript thread blocked. It can process other available work.

When the asynchronous operation completes, its continuation is scheduled for execution.

**Important:** Node.js does not make all JavaScript code execute simultaneously. CPU-intensive synchronous code can block the event loop.

### Interview-Ready Answer

Node.js handles concurrent requests using a single-threaded event-driven architecture and non-blocking I/O.

Although JavaScript execution generally happens on a single main thread, Node.js uses the Event Loop and libuv to manage asynchronous operations.

When a request involves an I/O operation, such as a database query or file reading, Node.js can delegate or initiate that operation without blocking the main JavaScript thread.

Meanwhile, the Event Loop can continue processing other available callbacks and requests.

Once the asynchronous operation completes, its callback or continuation is scheduled for execution.

This allows Node.js to handle multiple concurrent I/O operations efficiently without creating a separate JavaScript thread for every request.

However, CPU-intensive synchronous operations can block the Event Loop and affect application performance.

### Possible Follow-Up Questions

| Question | Key Concept |
|---|---|
| What is Event Loop? | Event scheduling and execution |
| What is libuv? | Async I/O and thread pool |
| What is non-blocking I/O? | Execution continues without waiting |
| What blocks Event Loop? | CPU-intensive synchronous code |
| Is Node.js completely single-threaded? | Main JS thread vs worker threads |
| Concurrency vs parallelism? | Interleaved progress vs simultaneous execution |

---

## Q10. Why Have You Worked With MongoDB and PostgreSQL?

### Concept

You have worked with both databases because they provide different approaches to data storage and management.

**MongoDB**

- NoSQL database
- Document-oriented
- Stores BSON documents
- Flexible schema

**PostgreSQL**

- Relational database
- Organizes data into tables and rows
- Supports relationships and constraints
- Uses SQL queries

### Interview-Ready Answer

I have worked with both MongoDB and PostgreSQL because they provide different approaches to data storage and management.

MongoDB is a NoSQL, document-oriented database that stores data in BSON documents. I explored its flexible schema structure and how it handles document-based data.

On the other hand, PostgreSQL is a relational database that organizes data into tables with rows and columns. It provides structured relationships, constraints and strong support for SQL queries.

Working with both databases helped me understand when flexible document-based storage is useful and when relational data modelling is more appropriate.

It also helped me develop a better understanding of database design and data management.

### Possible Follow-Up Questions

1. What is SQL vs NoSQL?
2. What is a primary key?
3. What is a foreign key?
4. What is normalization?
5. What is denormalization?
6. What are indexes?
7. What are ACID properties?
8. What is a MongoDB collection?
9. What is a MongoDB document?
10. What is the difference between embedding and referencing?

---

## Q11. What Is the Difference Between Docker and Kubernetes?

### Concept

**Docker:** A platform and set of tools used to build, package and run applications in containers.

**Kubernetes:** A container orchestration platform used to manage containerized applications across a cluster of machines.

Think about it:

- Docker helps you package and run your application.
- Kubernetes helps you manage many application containers in a production environment.

### Comparison

| Docker | Kubernetes |
|---|---|
| Builds and runs containers | Orchestrates containers |
| Containerization | Container orchestration |
| Dockerfile | Deployment manifests |
| Docker Compose | Deployments and Services |
| Runs containers | Scheduling, scaling and recovery |

### Interview-Ready Answer

Docker and Kubernetes serve different purposes in containerized application development.

Docker is primarily used for containerization. It allows developers to package an application along with its dependencies into a container so that it can run consistently across different environments.

Kubernetes, on the other hand, is a container orchestration platform. It manages containerized applications across multiple machines.

It provides features such as automated deployment, scaling, service discovery, load balancing and self-healing.

In simple terms, Docker helps us build and run containers, whereas Kubernetes helps us manage and orchestrate containers at scale.

---

# 4. Experience-Based Questions

## Q12. Explain the Architecture of the Banking Application You Worked On.

Your resume mentions:

- Banking application backend
- Core business logic
- Data flow
- Cloud integration and deployment exposure

It does not specify the complete application architecture. Do not invent one.

### Interview-Ready Answer

During my internship at Vibrant IT Solutions, I gained practical exposure to backend development for a banking application.

My work involved understanding backend business logic and application data flow. I also gained exposure to cloud integration and deployment workflows.

This experience helped me understand how backend components support banking application functionality and how application development connects with cloud deployment processes.

### Preparation Notes

Before the interview, document:

1. Actual modules you worked on.
2. Technologies you used.
3. Your individual responsibilities.
4. Database interactions.
5. Deployment process.
6. Challenges you faced and how you solved them.

Be ready to distinguish your own work from the work of the wider team.

---

## Q13. What Was Your Individual Contribution to Calotes?

Your experience includes:

- Co-Founder – Technical and Marketing
- E-commerce website development
- Digital marketing activities
- Content strategy and performance tracking

### Interview-Ready Answer

I am the Co-Founder of Calotes, a vintage and thrift brand, where I handle both technical and marketing responsibilities.

On the technical side, I contributed to developing and launching the brand's e-commerce website, which enabled customers to explore products and make purchases online.

Apart from development, I also worked on digital marketing activities, including content planning, marketing strategy and performance tracking.

This experience helped me understand both the technical and business aspects of building and operating an online product.

### Possible Follow-Up Questions

1. What technologies did you use?
2. What was your individual technical contribution?
3. How did you manage product data?
4. How did the purchasing workflow work?
5. How did you deploy the website?
6. What technical challenges did you face?
7. How did you track marketing performance?

---

# 5. Important Technical Vocabulary

| Term | Meaning |
|---|---|
| API | Interface for communication between software components |
| Endpoint | Address at which an API resource can be accessed |
| HTTP | Application-layer protocol for web communication |
| HTTPS | HTTP secured using TLS |
| DNS | System that resolves domain names into IP addresses |
| Event Loop | Coordinates asynchronous callback execution in Node.js |
| libuv | Library providing Node.js event loop and asynchronous I/O support |
| ORM | Object Relational Mapping |
| ODM | Object Data Modeling |
| Connection Pool | Reusable collection of database connections |
| Statelessness | Each request carries the information needed to process it |
| Horizontal Scaling | Adding more instances |
| Vertical Scaling | Increasing resources of an existing machine |
| Load Balancer | Distributes incoming traffic |
| Caching | Temporarily storing data for faster access |
| Idempotency | Repeated requests do not cause unintended repeated effects |
| ACID | Atomicity, Consistency, Isolation and Durability |
| Fault Tolerance | Ability to continue operating despite certain failures |
| High Availability | Designing for minimal service downtime |

---

# 6. Day 1 Revision Checklist

- [ ] Tell me about yourself
- [ ] What is backend development?
- [ ] Why did you choose backend development?
- [ ] What happens when a user visits a website?
- [ ] What is an API?
- [ ] What is REST architecture?
- [ ] How does a backend communicate with a database?
- [ ] Difference between backend developer and backend engineer
- [ ] What makes a backend system scalable and reliable?
- [ ] How does Node.js handle concurrent requests?
- [ ] Why have you worked with MongoDB and PostgreSQL?
- [ ] Difference between Docker and Kubernetes
- [ ] Explain your banking internship
- [ ] Explain your individual contribution to Calotes

---

# 7. Day 1 Study Strategy

Follow this sequence:

1. Read all explanations carefully.
2. Understand the practical examples.
3. Revise the interview-ready answers.
4. Close the notes and try explaining each topic in your own English.
5. Revisit the concepts where you get stuck.
6. Prepare actual implementation details for your internship and Calotes experience.

### Important Rules

- Do not memorize answers word by word.
- Every technical definition should have a practical example.
- Never claim implementation experience you cannot explain.
- If you do not know an answer, understand the underlying concept instead of memorizing a guess.
- Speak slowly and use simple, professional English.

---

**Day 1 Goal: Read → Understand → Revise → Explain in your own words.**

**Next Session:** Deeper Node.js fundamentals, followed by connecting these concepts to the KubePay backend architecture.
