# NGINX – Top 50 Interview Questions and Answers

**Simple English | Practical Examples | Real-World Use Cases**

---

## SECTION 1: NGINX FUNDAMENTALS

### 1. What is Nginx?

Nginx (pronounced **Engine-X**) is an open-source web server.

It is commonly used for:

- Serving static files like HTML, CSS, images, and JavaScript.
- Working as a reverse proxy.
- Load balancing incoming traffic.
- Caching responses.
- Handling multiple client connections efficiently.

**Example:**

Suppose 5,000 users access your website at the same time. Nginx can receive their requests and distribute them to your backend servers.

**Real-world use case:**

A Node.js application uses Nginx in front of its backend to manage incoming HTTP requests.

---

### 2. In which programming language is Nginx written?

Nginx is primarily written in **C language**.

C provides good performance and efficient memory management, which are important for handling many connections.

---

### 3. What are the main tasks of Nginx?

The main tasks of Nginx are:

1. **Web Server:** Serves static files such as HTML, CSS, images, and JavaScript.
2. **Reverse Proxy:** Receives client requests and forwards them to backend servers.
3. **Load Balancer:** Distributes traffic across multiple backend servers.
4. **HTTP Cache:** Stores responses to reduce repeated backend requests.
5. **Mail Proxy:** Can work as a proxy for mail protocols.

Nginx can also communicate with application servers using protocols such as FastCGI, SCGI, and uWSGI.

**Real-world use case:**

A React frontend sends API requests to Nginx. Nginx forwards those requests to a Node.js backend.

---

### 4. What is the official website of Nginx?

Official website: https://nginx.org/

---

### 5. What is the difference between Nginx and Apache?

Both Nginx and Apache are popular web servers, but they handle connections differently.

| Nginx | Apache |
|---|---|
| Uses an event-driven architecture. | Traditionally uses process-based or thread-based models. |
| Handles many connections efficiently. | Can use more resources with certain connection models. |
| Commonly used as a reverse proxy and load balancer. | Offers a large set of modules and configuration options. |
| Good for high-concurrency workloads. | Flexible for different application requirements. |
| Uses an asynchronous, non-blocking approach. | Supports multiple processing models. |

**Simple explanation:**

Nginx is designed to handle many simultaneous connections efficiently. Apache offers flexibility and a large module ecosystem.

**Real-world use case:**

You can use Nginx in front of Apache to handle incoming traffic and forward requests to Apache.

---

### 6. What are the types of Nginx versions?

Nginx provides two main release branches:

**1. Mainline Version**

- Contains the latest features and improvements.
- Receives new functionality more frequently.
- Useful when you need recent features.

**2. Stable Version**

- Focuses on stability.
- Receives important bug and security fixes.
- Often preferred by teams that prioritize predictable production deployments.

**Use case:**

For a production environment, choose a release branch according to your organization's stability and update policy.

---

### 7. What is the Master Process in Nginx?

The master process manages the Nginx worker processes.

Its responsibilities include:

- Reading the configuration file.
- Opening listening ports.
- Starting and managing worker processes.
- Reloading configuration.
- Controlling worker processes.

**Simple explanation:**

The master process manages Nginx, but it generally does not handle normal client requests itself.

---

### 8. What is a Worker Process in Nginx?

Worker processes handle incoming client requests.

They perform tasks such as:

- Accepting connections.
- Reading client requests.
- Processing requests.
- Sending responses.

**Simple explanation:**

The master process manages the workers, and the workers handle the actual traffic.

**Real-world use case:**

When users visit your website, Nginx worker processes handle their incoming requests.

---

### 9. What is the use of the `stub_status` directive?

The `stub_status` directive provides basic information about Nginx's current connection status.

It displays:

- Active connections.
- Accepted connections.
- Handled connections.
- Reading connections.
- Writing connections.
- Waiting connections.

**Example configuration:**

```nginx
server {
    listen 8080;

    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
```

Check the status:

```bash
curl http://127.0.0.1:8080/nginx_status
```

**Real-world use case:**

A DevOps engineer can check connection activity to understand whether Nginx is receiving heavy traffic.

**Important:** Restrict access to this endpoint. Do not expose internal server statistics publicly.

---

### 10. What is the purpose of the `-s` parameter in Nginx?

The `-s` parameter is used to send a signal to the Nginx master process.

It is used to control a running Nginx server.

**Example:**

```bash
nginx -s reload
```

This reloads the Nginx configuration.

Other supported signals include:

```bash
nginx -s stop
nginx -s quit
nginx -s reopen
```

---

### 11. What are the main controls used in Nginx?

Nginx supports four important control signals:

| Command | Purpose |
|---|---|
| `stop` | Stops Nginx immediately. |
| `quit` | Gracefully stops Nginx after handling active requests. |
| `reload` | Reloads the configuration. |
| `reopen` | Reopens log files. |

**Example:**

```bash
sudo nginx -s reload
```

**Use case:**

After changing the Nginx configuration, use `reload` to apply the changes without unnecessarily stopping the server.

---

### 12. What is the C10K problem?

The C10K problem refers to the challenge of handling around **10,000 simultaneous client connections** efficiently.

Traditional server architectures could consume significant memory and system resources when handling a large number of connections.

Nginx uses an event-driven architecture to handle many concurrent connections efficiently.

**Real-world use case:**

A popular website receives thousands of simultaneous requests. Nginx helps manage these connections without creating a separate process for every request.

---

### 13. How can you run Nginx on a port other than 80?

You can change the `listen` directive inside the server block.

**Example:**

```nginx
server {
    listen 8081;
    server_name localhost;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Now access:

```text
http://localhost:8081
```

**Real-world use case:**

You may run different websites or services on different ports.

---

### 14. How can you add modules to Nginx?

Nginx supports two types of module integration:

**1. Static Modules**

These are included during the Nginx build process.

**2. Dynamic Modules**

These can be loaded through configuration using the `load_module` directive, if the Nginx build supports them.

**Example:**

```nginx
load_module modules/ngx_http_example_module.so;
```

**Real-world use case:**

You may need an additional Nginx module to support a particular feature.

**Important:** The original source says runtime module selection is not supported. That statement is not universally true for modern Nginx because dynamic modules are supported.

---

### 15. What is a Directive in Nginx?

A directive is an instruction written inside the Nginx configuration file.

Directives control how Nginx behaves.

**Example:**

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

Here:

- `listen` defines the port.
- `server_name` defines the domain.
- `location` matches a request URL.
- `root` defines the directory containing website files.
- `index` defines the default file.

**Real-world use case:**

Directives help configure routing, caching, security, proxying, and other server behaviour.

---

### 16. What is the advantage of using a Reverse Proxy Server?

A reverse proxy sits between clients and backend servers.

It receives client requests and forwards them to the appropriate backend.

**Advantages:**

- Hides internal backend server details.
- Helps manage incoming traffic.
- Supports load balancing.
- Can provide SSL/TLS termination.
- Can cache responses.
- Adds an additional layer for security controls.

**Example:**

```text
Client
   |
   v
Nginx
   |
   v
Node.js Backend
   |
   v
Database
```

**Real-world use case:**

Instead of exposing your Node.js server directly to the internet, you expose Nginx and let it forward requests to your backend.

---

### 17. How can you configure Nginx to use port 81 instead of port 80?

Add the following configuration:

```nginx
server {
    listen 81;
    server_name localhost;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

Then test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Access the application:

```text
http://localhost:81
```

**Use case:**

Running a website on a custom port during development or testing.

---

### 18. How can you preserve double slashes in URLs in Nginx?

Nginx provides the `merge_slashes` directive.

By default, it is enabled and combines consecutive slashes in a URI.

To preserve consecutive slashes, use:

```nginx
server {
    listen 80;
    server_name example.com;

    merge_slashes off;
}
```

**Syntax:**

```nginx
merge_slashes on;
merge_slashes off;
```

**Default:** `on`

**Context:** `http` and `server`.

**Use case:**

This can be useful when an application needs to distinguish URLs containing consecutive slashes.

---

### 19. What is `ngx_http_upstream_module` used for?

The `ngx_http_upstream_module` is used to define groups of backend servers.

Nginx can distribute requests across these servers.

**Example:**

```nginx
http {
    upstream backend_servers {
        server 127.0.0.1:3000;
        server 127.0.0.1:3001;
        server 127.0.0.1:3002;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend_servers;
        }
    }
}
```

**Simple explanation:**

Instead of sending every request to one backend, Nginx can distribute requests among multiple backend servers.

**Real-world use case:**

If your application runs on three Node.js instances, Nginx can distribute incoming traffic among them.

---

### 20. What is the C10K problem?

This is the same concept discussed in Question 12.

C10K means handling approximately 10,000 simultaneous client connections efficiently.

Nginx addresses this challenge through its event-driven and non-blocking architecture.

---

## SECTION 2: NGINX FEATURES AND CONFIGURATION

### 21. What is an Nginx server?

Nginx is an open-source web server and reverse proxy.

It supports HTTP, HTTPS, and mail proxy functionality for protocols such as SMTP, POP3, and IMAP.

It is known for:

- High concurrency.
- Good performance.
- Low memory usage.
- Reverse proxy functionality.
- Load balancing.

**Pronunciation:** Engine-X.

---

### 22. In which language is Nginx written?

Nginx is primarily written in **C language**.

---

### 23. What is the official website of Nginx?

https://nginx.org/

---

### 24. What is the difference between Apache and Nginx?

Nginx uses an event-driven architecture to manage multiple connections efficiently.

Apache supports different processing models, including process-based and threaded approaches.

**Main difference:**

Nginx is commonly selected for high concurrency and reverse proxy workloads, while Apache is known for its flexibility and module ecosystem.

**Use case:**

Nginx can receive incoming traffic and forward requests to Apache or another application server.

---

### 25. What are the main features of Nginx?

Important features include:

1. **High Concurrency:** Handles many simultaneous connections.
2. **Low Memory Usage:** Uses resources efficiently.
3. **Load Balancing:** Distributes requests among backend servers.
4. **Reverse Proxy:** Forwards requests to backend services.
5. **Caching:** Stores responses to reduce backend workload.
6. **Auto Indexing:** Can generate directory listings when configured.
7. **Fault Tolerance:** Can route traffic to other available upstream servers depending on the configuration.

**Real-world use case:**

A production application can use Nginx for reverse proxying, load balancing, and caching.

---

### 26. How can you start Nginx on a port other than 80?

Update the server block:

```nginx
server {
    listen 8080;
    server_name localhost;
}
```

Then run:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

**Use case:**

Running multiple services on different ports.

---

### 27. Where is the Nginx Process ID stored?

The Process ID (PID) of the Nginx master process is stored in a PID file.

A common Linux package installation location is:

```text
/run/nginx.pid
```

Another possible location, depending on how Nginx was installed, is:

```text
/usr/local/nginx/logs/nginx.pid
```

You can inspect the configured PID file using:

```bash
grep -n "pid" /etc/nginx/nginx.conf
```

**Use case:**

The PID helps system tools identify and control the running Nginx master process.

---

### 28. How can you add modules to Nginx?

Nginx modules can be added as:

- Static modules, included during compilation.
- Dynamic modules, loaded at runtime when supported.

**Example:**

```nginx
load_module modules/ngx_http_example_module.so;
```

The module file and Nginx build must be compatible.

---

### 29. What is the advantage of a Reverse Proxy Server?

A reverse proxy hides the internal structure of backend servers from clients.

It also helps with:

- Load balancing.
- SSL termination.
- Caching.
- Traffic management.
- Security controls.

**Example:**

```text
Internet
   |
   v
Nginx Reverse Proxy
   |
   +------ Backend 1
   |
   +------ Backend 2
```

**Use case:**

Backend servers can remain on private network addresses while Nginx handles public traffic.

---

### 30. How can you keep double slashes in URLs?

Use the `merge_slashes` directive:

```nginx
merge_slashes off;
```

By default:

```nginx
merge_slashes on;
```

It can be configured in the `http` or `server` context.

**Use case:**

Useful when the backend application needs to receive URLs with consecutive slashes unchanged.

---

### 31. What is `ngx_http_upstream_module`?

It defines groups of backend servers that Nginx can use.

These groups can be referenced by directives such as:

- `proxy_pass`
- `fastcgi_pass`
- `uwsgi_pass`
- `scgi_pass`
- `memcached_pass`

**Example:**

```nginx
upstream app {
    server 127.0.0.1:3000;
    server 127.0.0.1:3001;
}
```

**Use case:**

Distributing traffic between multiple backend instances.

---

### 32. What is the C10K problem?

C10K refers to the challenge of handling 10,000 simultaneous client connections.

Nginx uses an event-driven architecture to handle a large number of connections efficiently.

---

### 33. What is the use of `stub_status` and `sub_filter` directives?

**1. `stub_status`**

It provides basic Nginx connection statistics.

Example:

```nginx
location /nginx_status {
    stub_status;
}
```

It can show:

- Active connections.
- Accepted connections.
- Handled connections.
- Reading, writing, and waiting connections.

**2. `sub_filter`**

It searches for a particular string in a response and replaces it with another string.

Example:

```nginx
location / {
    sub_filter 'old-domain.com' 'new-domain.com';
    sub_filter_once off;
}
```

**Use case:**

- `stub_status`: Monitoring basic server activity.
- `sub_filter`: Replacing text in responses when proxying content.

---

### 34. Does Nginx support decompressing gzip responses?

Yes. Nginx provides the `ngx_http_gunzip_module`.

The `gunzip` module decompresses gzip-encoded responses when the client does not support gzip encoding.

**Example:**

```nginx
location / {
    gunzip on;
}
```

**Important difference:**

`gunzip` decompresses responses. It is not used to compress requests sent to an upstream server.

**Use case:**

A backend sends a gzip-compressed response, but a client cannot handle gzip. Nginx can decompress the response before sending it to that client.

---

### 35. How can you get the current time in Nginx?

Nginx provides time-related variables, including:

- `$time_iso8601`
- `$time_local`

The source also mentions `$date_gmt` and `$date_local`, which are SSI-related variables.

**Example using a response header:**

```nginx
add_header X-Server-Time $time_iso8601;
```

**Use case:**

Adding a server timestamp to responses for debugging or request analysis.

---

### 36. How can you add modules to Nginx?

Modules can be included during compilation or loaded dynamically if supported.

**Static module:** Included during the build.

**Dynamic module:** Loaded through the `load_module` directive.

Example:

```nginx
load_module modules/ngx_http_example_module.so;
```

---

### 37. How does Nginx handle HTTP requests?

Nginx uses an **event-driven architecture**.

The basic flow is:

1. A client sends an HTTP request.
2. The operating system notifies Nginx when a socket is ready.
3. The Nginx event loop processes the event.
4. Nginx reads and processes the request.
5. It sends a response to the client.

A worker process can manage many connections without creating a separate thread for every connection.

**Simple explanation:**

Nginx does not need one dedicated process for every incoming request. It uses an event loop to manage many connections efficiently.

**Real-world use case:**

A website receives thousands of requests at the same time. Nginx can manage these connections efficiently using its worker processes.

---

### 38. How can you prevent requests with undefined server names?

You can configure a default server block to reject requests that do not match your expected hostnames.

**Example:**

```nginx
server {
    listen 80 default_server;
    server_name "";

    return 444;
}
```

**What is 444?**

444 is a special, non-standard Nginx response code that closes the connection without sending a normal HTTP response.

**Use case:**

Rejecting unwanted requests that do not match your configured hostnames.

**Important:** Test the default server configuration carefully, especially if you host multiple websites on the same port.

---

### 39. What are some special features of Nginx?

Some important features are:

1. Reverse Proxy.
2. Layer 7 Load Balancing.
3. URL Rewriting.
4. HTTP Caching.
5. SSL/TLS Termination.
6. Support for regular expressions through PCRE-compatible functionality.
7. On-the-fly binary upgrade support.
8. Embedded Perl support in relevant builds.

**Real-world use case:**

Nginx can handle HTTPS, route API requests, distribute traffic, and cache responses in a production environment.

---

### 40. How can you reload the Nginx configuration file?

Use:

```bash
sudo nginx -s reload
```

Or, when Nginx is managed by systemd:

```bash
sudo systemctl reload nginx
```

Before reloading, test the configuration:

```bash
sudo nginx -t
```

**Use case:**

After updating a domain, reverse proxy, or SSL configuration, reload Nginx to apply the changes.

---

## SECTION 3: PRACTICAL NGINX QUESTIONS

### 41. What is the difference between Apache and Nginx?

Nginx uses an event-driven, non-blocking architecture.

Apache supports multiple processing models and provides a large module ecosystem.

**Simple comparison:**

- Nginx efficiently handles many simultaneous connections.
- Apache provides flexible configuration and modules.
- Both can serve websites and work with backend applications.

**Use case:**

Choose based on application requirements, workload, existing infrastructure, and team experience.

---

### 42. How can you run Nginx on a different port?

Change the `listen` directive.

Example:

```nginx
server {
    listen 8081;
    server_name example.com;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

Test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

### 43. Where is the Nginx PID file stored?

The PID file stores the process ID of the Nginx master process.

Common locations include:

```text
/run/nginx.pid
```

or:

```text
/usr/local/nginx/logs/nginx.pid
```

The actual location depends on the installation and configuration.

---

### 44. What is the purpose of the `-s` parameter?

The `-s` option sends a signal to the Nginx master process.

Examples:

```bash
nginx -s stop
nginx -s quit
nginx -s reload
nginx -s reopen
```

**Use case:**

Controlling a running Nginx server from the terminal.

---

### 45. How can you add modules to Nginx?

Nginx supports static and dynamic modules.

- Static modules are included during compilation.
- Dynamic modules can be loaded using `load_module` if supported.

Example:

```nginx
load_module modules/ngx_http_example_module.so;
```

---

### 46. Is it possible to replace a Nginx 502 error with a 503 error?

Yes. Nginx allows you to handle error responses using the `error_page` directive.

- **502 Bad Gateway:** Nginx received an invalid response from an upstream server.
- **503 Service Unavailable:** The service is temporarily unavailable.

**Example:**

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://backend;
        proxy_intercept_errors on;
    }

    error_page 502 =503 /error_page.html;

    location = /error_page.html {
        internal;
        root /var/www/html;
    }
}
```

**Important:**

The original source uses `fastcgi_intercept_errors`, which applies to FastCGI responses. For a `proxy_pass` setup, use `proxy_intercept_errors`.

**Real-world use case:**

If your backend is unavailable, you can return a custom service-unavailable page to users.

---

### 47. How can you preserve double slashes in URLs?

Use:

```nginx
merge_slashes off;
```

The default is:

```nginx
merge_slashes on;
```

This directive can be configured in the `http` and `server` contexts.

---

### 48. What is `ngx_http_upstream_module` used for?

It defines a group of backend servers.

Example:

```nginx
upstream backend {
    server 127.0.0.1:3000;
    server 127.0.0.1:3001;
}
```

Then use:

```nginx
location / {
    proxy_pass http://backend;
}
```

**Use case:**

Load balancing across multiple application instances.

---

### 49. How can you reopen Nginx log files?

Use:

```bash
sudo nginx -s reopen
```

This tells Nginx to reopen its log files.

**Real-world use case:**

Log rotation tools may rename or replace log files. Nginx needs to reopen the files so it continues writing logs to the correct location.

---

### 50. How can you start and stop the Nginx server?

Nginx can be controlled through systemd on Linux systems that use it.

**Start Nginx:**

```bash
sudo systemctl start nginx
```

**Stop Nginx:**

```bash
sudo systemctl stop nginx
```

**Restart Nginx:**

```bash
sudo systemctl restart nginx
```

**Reload Nginx:**

```bash
sudo systemctl reload nginx
```

**Check status:**

```bash
sudo systemctl status nginx
```

**Enable Nginx at system startup:**

```bash
sudo systemctl enable nginx
```

**Real-world use case:**

After deploying an application or configuring a web server, you may need to start, stop, restart, or reload Nginx.

---

# BONUS: IMPORTANT NGINX COMMANDS FOR DEVOPS INTERVIEWS

| Command | Purpose |
|---|---|
| `nginx -v` | Shows Nginx version. |
| `nginx -V` | Shows version and build configuration. |
| `nginx -t` | Tests configuration syntax. |
| `nginx -T` | Tests and prints the complete configuration. |
| `nginx -s reload` | Reloads configuration. |
| `nginx -s stop` | Stops Nginx immediately. |
| `nginx -s quit` | Gracefully stops Nginx. |
| `nginx -s reopen` | Reopens log files. |
| `systemctl status nginx` | Checks service status. |
| `systemctl restart nginx` | Restarts Nginx. |

---

# BONUS: IMPORTANT NGINX CONFIGURATION EXAMPLE

This is a practical reverse proxy configuration for a Node.js backend running on port 5000.

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**How does it work?**

1. A user visits `example.com`.
2. The request reaches Nginx on port 80.
3. Nginx forwards the request to the Node.js backend on port 5000.
4. Node.js processes the request.
5. Nginx sends the backend response back to the client.

**Why is this useful?**

- The backend does not need to be directly exposed to the internet.
- Nginx handles incoming HTTP traffic.
- It can manage SSL, caching, and load balancing.
- It provides a common entry point for multiple backend services.

---

# QUICK INTERVIEW REVISION

Before an interview, make sure you can explain these concepts clearly:

- What is Nginx?
- Nginx vs Apache.
- Reverse Proxy vs Load Balancer.
- Master Process vs Worker Process.
- Event-driven architecture.
- C10K problem.
- Nginx configuration file.
- `server` and `location` blocks.
- `proxy_pass` directive.
- `upstream` module.
- `stub_status` directive.
- Nginx reload vs restart.
- How to configure Nginx for a Node.js backend.
- How to test Nginx configuration.
- How Nginx helps in production deployment.

**Interview Tip:** Don't just memorize definitions. Be ready to explain how Nginx sits in front of a backend application and forwards incoming requests to it. This is one of the most useful practical concepts for a Backend/DevOps fresher.

---
