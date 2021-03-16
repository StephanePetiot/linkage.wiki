# Linkage Project
Welcome to the Linkage Wiki !

The aim of this section is to provide documentation for the Linkage project, about its code, its stack and architecture, but also some details about technologies that are involved in the project, and how to make things work !

## Summary
### Architecture
Linkage is provided as a web application built upon several frameworks and databases interacting with each other. To better understand how the software works, you can visit the Linkage Architecture Diagram accessible via the following link :
* Linkage Architecture

### Technologies
Linkage is provided as a Django application using Python 3. Frontend uses React library and data is stored under a PostgreSQL database.

Django is a robust and performant Python framework to build web applications, but its backend alone can only process HTTP request in a synchronous way.
Some of the features of Linkage involves tasks like graph processing, data retrieving, etc. that need to be scheduled and runned asynchronously. In that way, dynamic behaviours are executed and possibly visible on the client's browser without refreshing the page.

One way to implement this is to use WebSockets. WebSockets allows to establish a bidirectional communication between a client (the browser) and a server, the client receiving in an event-driven way successful responses to a previously sent request.
To implement this with Django, we use Django Channels, that is an extension package allowing Django to handle asynchronous requests. Beyond HTTP, it is then possible to handle WebSockets, HTTP2, IoT Protocols, chat protocols, etc. Django Channels is built upon a Python specification called ASGI (Asychronous Server Gateway Interface), successor to WSGI (Web Server Gateway Interface).

